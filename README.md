# Implementar wake word por VAD + STT

Guía para añadir activación por voz en cualquier proyecto **sin modelo wake dedicado**.

El micrófono permanece abierto en un bucle. Cada ~30 ms se calcula la energía del audio (RMS). Si supera un umbral, se graban unos segundos, se envían a STT y se comprueba si el texto contiene la frase de activación (ej. «amigo», «hey assistant»).

---

## 1. Bucle principal (`wait_for_wake`)

Este es el único bucle del mecanismo wake. Corre de forma continua hasta que devuelve activación o se pide apagado.

```mermaid
flowchart TD
    START([Abrir micrófono 16 kHz]) --> WHILE

    WHILE["while True"]
    WHILE --> A{should_stop?}
    A -->|sí| EXIT([raise Shutdown / return])
    A -->|no| B{poll_activate?}
    B -->|sí| OK([return activado])
    B -->|no| C{is_paused?}
    C -->|sí| D[sleep 150 ms]
    D --> WHILE
    C -->|no| E[Leer 1 frame ~30 ms]
    E --> F{RMS ≥ umbral?}
    F -->|no| WHILE
    F -->|sí| G[Grabar probe_seconds de audio]
    G --> H[STT → texto]
    H --> I{texto contiene frase wake?}
    I -->|sí| OK
    I -->|no| WHILE
```

**Callbacks opcionales** (se evalúan en cada vuelta del `while`):

| Callback | Retorno | Uso |
|----------|---------|-----|
| `should_stop()` | `True` → salir | Apagado del proceso |
| `poll_activate()` | `True` → activar | Botón / toque en pantalla |
| `is_paused()` | `True` → saltar frame | Mientras suena TTS u otro audio |

---

## 2. Secuencia al detectar voz

Una sola pasada por el probe STT (no es un bucle; tras fallar se vuelve al `while` del diagrama anterior).

```mermaid
sequenceDiagram
    participant Loop as wait_for_wake
    participant Mic as Micrófono
    participant STT as STT

    Note over Loop,Mic: Dentro del while — RMS < umbral
    Loop->>Mic: leer frames (descartar)

    Note over Loop,Mic: RMS ≥ umbral — inicia probe
    Loop->>Mic: grabar N segundos (ventana fija)
    Loop->>STT: audio WAV + language + initial_prompt
    STT-->>Loop: texto

    alt frase wake en texto
        Loop-->>Loop: return activado
    else no coincide
        Loop-->>Loop: continue (siguiente vuelta del while)
    end
```

**Probe:** tras el primer frame con RMS alto, se capturan `probe_seconds` (ej. 3 s) sin volver a medir energía.  
`n_frames = probe_seconds × 1000 / frame_ms` (con `frame_ms = 30` → 100 frames para 3 s).

---

## 3. Funciones a implementar

| Función | Descripción |
|---------|-------------|
| `frame_rms(mono)` | `sqrt(mean(x²))` sobre un frame PCM |
| `pcm_to_wav_bytes(pcm)` | Serializar mono 16 kHz a WAV |
| `normalize_wake_text(text)` | Minúsculas, sin tildes, solo letras/números |
| `transcript_has_wake_phrase(text)` | `True` si alguna frase wake está en el texto |
| `transcribe_wake(wav_bytes)` | Llamada STT; devuelve `str` |
| `wait_for_wake(...)` | Bucle de la sección 1 |

Constantes habituales:

```python
SAMPLE_RATE = 16000
FRAME_MS = 30
FRAME_SAMPLES = 480  # 16000 * 30 / 1000
```

---

## 4. Código de referencia

### 4.1 Energía y coincidencia de frase

```python
import re
import unicodedata

WAKE_PHRASES = ("amigo", "hola amigo", "oye amigo")

def frame_rms(mono) -> float:
    return float((mono * mono).mean() ** 0.5)

def normalize_wake_text(text: str) -> str:
    t = text.lower()
    t = re.sub(r"[\u0300-\u036f]", "", unicodedata.normalize("NFD", t))
    t = re.sub(r"[^a-z0-9\s]", " ", t)
    return t

def transcript_has_wake_phrase(text: str) -> bool:
    lower = normalize_wake_text(text)
    return any(p in lower for p in WAKE_PHRASES)
```

### 4.2 `wait_for_wake`

```python
def wait_for_wake(
    transcribe_fn,
    *,
    energy_threshold: float = 0.018,
    probe_seconds: float = 3.0,
    poll_activate=None,
    is_paused=None,
    should_stop=None,
) -> bool:
    n_probe = max(1, int(probe_seconds * 1000 / FRAME_MS))

    with open_microphone_stream(SAMPLE_RATE, FRAME_SAMPLES) as stream:
        while True:
            if should_stop and should_stop():
                raise Shutdown()
            if poll_activate and poll_activate():
                return True
            if is_paused and is_paused():
                time.sleep(0.15)
                continue

            mono = read_frame(stream)
            if frame_rms(mono) < energy_threshold:
                continue

            chunks = []
            for _ in range(n_probe):
                if should_stop and should_stop():
                    raise Shutdown()
                if poll_activate and poll_activate():
                    return True
                chunks.append(read_frame_pcm16(stream))

            wav = pcm_to_wav_bytes(join_chunks(chunks))
            try:
                text = transcribe_fn(wav)
            except Exception:
                continue

            if transcript_has_wake_phrase(text):
                return True
```

### 4.3 Cliente STT (HTTP)

Fijar `language` e `initial_prompt` con las frases wake mejora la detección.

```
POST /transcribe
{ "audioBase64": "...", "mimeType": "audio/wav",
  "language": "es", "initialPrompt": "amigo, hola amigo, oye amigo" }
→ { "text": "hola amigo" }
```

```python
def transcribe_wake(wav_bytes: bytes, api_url: str) -> str:
    payload = {
        "audioBase64": base64.b64encode(wav_bytes).decode("ascii"),
        "mimeType": "audio/wav",
        "language": "es",
        "initialPrompt": "amigo, hola amigo, oye amigo",
    }
    # POST a api_url/transcribe → devolver payload["text"]
```

### 4.4 Uso en la aplicación

```python
def is_paused():
    return app_is_playing_audio()  # ej. durante TTS

while running:
    if wait_for_wake(transcribe_wake, is_paused=is_paused):
        on_wake_detected()  # tu lógica: grabar pregunta, etc.
```

---

## 5. Misma lógica en navegador

| Paso Python | Equivalente web |
|-------------|-----------------|
| Bucle `while` + leer frame | `requestAnimationFrame` + `AnalyserNode` |
| `frame_rms` | RMS sobre `getByteTimeDomainData` |
| Grabar probe | `MediaRecorder` durante 3000 ms |
| `transcribe_wake` | `fetch('/transcribe', …)` |
| `transcript_has_wake_phrase` | Misma función en JS |

```javascript
function transcriptHasWakePhrase(text) {
  var lower = normalizeWakeText(text);
  return WAKE_PHRASES.some(function (p) { return lower.indexOf(p) >= 0; });
}

// En cada frame: si rms >= 0.018 durante >400 ms y pasaron >2.8 s desde último probe
// → MediaRecorder 3 s → fetch transcribe → transcriptHasWakePhrase → on_wake
```

---

## 6. Parámetros

| Parámetro | Valor típico | Función |
|-----------|--------------|---------|
| `energy_threshold` | `0.018` | RMS mínimo para iniciar probe |
| `probe_seconds` | `3.0` | Segundos de audio enviados al STT |
| `frame_ms` | `30` | Tamaño de cada lectura del micrófono |
| `language` | `es` | Idioma del STT |
| `initial_prompt` | frases wake | Prompt del STT |
| `is_paused` cooldown | `1500 ms` tras TTS | Evita que el altavoz reactive el wake |
