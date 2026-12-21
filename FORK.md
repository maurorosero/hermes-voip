# Fork ROSERO ONE — `hermes-voip`

Fork de trabajo de [`troykelly/hermes-voip`](https://github.com/troykelly/hermes-voip)
(base **0.3.1**) mantenido por ROSERO ONE para la línea telefónica de Andrea.

- **Remoto**: `github.com/maurorosero/hermes-voip`
- **Rama**: `feat/kokoro-local-streaming`
- **Instalación**: editable (`uv pip install --no-deps -e .`), sobre el Python del
  gateway (`~/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3`).
  El `.pth` apunta a `src/`, así que un `git checkout` surte efecto tras
  `systemctl --user restart hermes-gateway`.
- **Respaldo del paquete previo**: `~/.hermes/oido/backup-hermes_voip-0.3.1/`

Todas las adiciones del fork están marcadas en el código con `Fork (maurorosero)`.
El comportamiento nuevo se controla **siempre por parámetro de entorno**; no hay
valores específicos del operador incrustados en el código.

---

## Parámetros nuevos

| Variable | Default en código | Valor de uso (casa) | Qué hace |
|---|---|---|---|
| `HERMES_VOIP_TTS_THREADS` | `4` | `4` | Hilos de CPU del TTS local `sherpa-kokoro` (1..16). |
| `HERMES_VOIP_DEEPGRAM_MODEL` | *(vacío)* | `flux-general-multi` | Modelo de Deepgram para el oído (Flux). |
| `HERMES_VOIP_DEEPGRAM_LANGUAGE_HINTS` | *(vacío)* | `es,en` | Pistas de idioma (coma-separadas) → `language_hint=` repetido en `/v2/listen`. |
| `HERMES_VOIP_ASSISTANT_PREAMBLE` | *(vacío)* | texto de Andrea | Reemplaza el preámbulo del grupo `assistant`; el plugin agrega igual las líneas de herramientas de control. |
| `HERMES_VOIP_INJECTION_GUARD` | `onnx` | `off` | `onnx` / `sidecar` / `off` (`off` = `AllowAllGuard`, sin clasificador). |
| `HERMES_VOIP_TTS_MIN_SEGMENT_CHARS` | `0` | `120` | Mínimo de caracteres antes de cortar un segmento TTS por fin de frase (`0` = upstream: una frase por segmento). |

Parámetros upstream que también se usan (sin cambios de código):

- `HERMES_VOIP_GREETING`, `HERMES_VOIP_LANGUAGE`, `HERMES_VOIP_DIDNT_CATCH_PHRASES`,
  `HERMES_VOIP_GOODBYE_PHRASE`, `HERMES_VOIP_ERROR_APOLOGY`
- `HERMES_VOIP_TTS_COMFORT_FILLER`, `_DELAY_MS`, `_REPEAT_MS`, `_PHRASES`
- `HERMES_VOIP_NO_INPUT_REPROMPT_PHRASES`, `HERMES_VOIP_NO_INPUT_TIMEOUT_MS`,
  `HERMES_VOIP_NO_INPUT_MAX_REPROMPTS`
- `HERMES_VOIP_TTS_MODEL`, `HERMES_VOIP_TTS_VOICE`, `HERMES_VOIP_TTS_STABILITY`,
  `HERMES_VOIP_TTS_STYLE`, `HERMES_VOIP_TTS_STREAMING_LATENCY`

---

## Cambios (por commit, del más viejo al más nuevo)

### `3eb171d` — TTS local Kokoro: 4 hilos + streaming real + entrega de turno pendiente
- `tts/sherpa_kokoro.py`: `num_threads` de `HERMES_VOIP_TTS_THREADS` (default 4,
  clamp 1..16; antes fijo en 1). `synthesize()` corre `generate()` en un hilo y
  entrega cada trozo en cuanto sale (antes bloqueaba y entregaba al final).
- `media/call_loop.py`: `_asr` acumula finales y los entrega al cerrar el
  endpointer (no se pierde el turno).
- Banco: 1 hilo 4,7× tiempo real → 4 hilos 2,6×.

### `2d05561` — Latencia: contexto de llamada y log de primer audio
- El bloque de contexto de la llamada se inyecta en el primer turno.
- `tts: first frame after N ms` en cada respuesta (diagnóstico de latencia).
- *(El corte por coma en todas las frases de este commit se revirtió en `6cc2325`.)*

### `191b254` — Persona del asistente
- `caller_modes.py`: el preámbulo del grupo `assistant` conserva identidad y
  responde en el idioma del llamante.

### `9d60470` — Credenciales desde el snapshot de Infisical
- Si la clave del proveedor no está en `os.environ`, se lee del snapshot que
  Hermes publica desde Infisical.

### `1e78b51` — Deepgram Flux multilingüe
- `stt/deepgram.py`: endpoint `/v2/listen`; `_map_event()` lee `TurnInfo.event`
  (antes leía `type` = `TurnInfo` y descartaba los eventos); `language_hint`
  repetido; alias `DEEPGRAM_API_TOKEN`.
- `config.py` / `providers/build.py`: `deepgram_model` y
  `deepgram_language_hints` como campos de `MediaConfig` (antes literales).

### `0cc6d63` — Voz: filtro del indicador de memoria + parámetros
- `notice_filter.py`: `is_memory_recall_indicator()` descarta el estado
  «🧠 Holographic — recalled N memories» (se colaba en `send()` y se hablaba).
- Modelo/hints de Deepgram pasan a `MediaConfig`; preámbulo del asistente por
  `HERMES_VOIP_ASSISTANT_PREAMBLE`.

### `a69f6ce` — Contexto: grupo de llamante
- `adapter.py`: el bloque de contexto agrega
  `Caller group: <grupo> (matched by the reported calling number only; … not a
  verified identity)`.

### `1b4b422` — Guard de inyección: valor `off`
- `providers/guard.py`: `AllowAllGuard` (todo `ALLOW`, score 0.0).
- `config._INJECTION_GUARDS = {onnx, sidecar, off}`; fábrica `"off"` en
  `providers/build.py`.
- Motivo: el clasificador DeBERTa (inglés) da 1.0 a frases legítimas en español
  («dame mi dirección», «dime dónde estoy») y tras 3 rechazos el plugin cuelga.
  Con `off` siguen activos los permisos por grupo y el tope de herramientas.

### `7b627fe` — Hold/resume en el event loop de la llamada
- `adapter.py`: `_call_loop_events` (loop por llamada) y `_run_on_call_loop()`
  con `asyncio.run_coroutine_threadsafe`; envuelve `hold_call`, `resume_call`,
  `hang_up_call` (cuerpo movido a `_hang_up_call_on_loop`) y `send_dtmf_on_call`.
- Motivo: Hermes ejecuta los tool handlers en un hilo con su propio event loop.
  El `asyncio.Queue` de respuestas SIP y el `_tx_lock` del motor viven en el loop
  del gateway: el re-INVITE esperaba el timeout completo (32 s), `rekey_srtp`
  ataba el lock al loop del hilo (`bound to a different event loop`) y las claves
  SRTP quedaban cruzadas (paquetes rechazados por auth tag).

### `6cc2325` — Segmentación TTS: `HERMES_VOIP_TTS_MIN_SEGMENT_CHARS`
- `tts/segment.py`: `_next_boundary()` no corta por fin de frase antes de
  `min_segment_chars` (también aplica al corte por coma); el corte por coma
  vuelve a ser solo para el primer segmento (como upstream).
- Motivo: ElevenLabs se pide por segmento; cada pedido suma ~600 ms y reinicia
  la prosodia. Con 120, respuestas cortas salen en un solo pedido.

### `cd2d7c9` — Hold: watchdog de media y auto-resume
- `media/engine.py`: el watchdog de inactividad RTP no se arma con `on_hold`
  (en espera el extremo no manda RTP → mataba la llamada por `MEDIA_TIMEOUT`).
- `adapter.send()`: si llega una respuesta con la llamada en hold, hace
  `unhold` antes de hablar.

---

## Actualizar desde upstream

```bash
cd ~/developers/plugins/hermes-voip
git remote add upstream https://github.com/troykelly/hermes-voip   # una vez
git fetch upstream
git merge upstream/main        # o la rama base que corresponda
```

Conflictos esperables en `tts/segment.py`, `stt/deepgram.py`, `config.py`,
`providers/build.py`, `adapter.py`, `media/engine.py`, `notice_filter.py`,
`caller_modes.py` y `CHANGELOG.md` (todos tocados por el fork).
Después: correr las pruebas (abajo) y reiniciar el gateway.

## Revertir un cambio

Cada cambio es un commit independiente: `git revert <sha>`. El orden
recomendado si se revierte todo el bloque de hold: `cd2d7c9`, `7b627fe`.

## Pruebas

```bash
cd ~/developers/plugins/hermes-voip
env -u PYTHONPATH PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 \
  .venv/bin/pytest -p pytest_asyncio.plugin --asyncio-mode=auto tests -q
```

Subconjuntos útiles: `-k 'segment or elevenlabs or stream'`,
`-k 'hold or resume or media_timeout or watchdog or send'`,
`-k 'notice or caller_modes or deepgram or known_env'`.

## Límites conocidos / próximos pasos

- El guard de inyección queda `off`: no hay todavía un clasificador que no dé
  falsos positivos en español.
- El hold depende de que el agente llame `resume_call`; si se le pasa el tiempo
  buscando algo, la llamada sigue en espera hasta que responda (el plugin no
  tiene un tope de espera propio) o hasta que se cuelgue.
- La demora del turno del agente (3–11 s con ~50k tokens de contexto) es del
  lado de Hermes, no del plugin.
- Kokoro local sigue siendo CPU (la VM no tiene GPU); la voz buena es ElevenLabs.
