# Historial de cambios

## v2.0.1 — Latencia del TTS neuronal

- **El audio empieza casi de inmediato:** la voz neuronal (Claudia / Aldo) se entrega por tandas de oraciones en vez de
  esperar a sintetizar el fragmento completo. Antes pasaban ~5 s entre dar Play y oír la primera palabra.
- **Saltar de párrafo o cambiar la velocidad ya no deja silencios largos:** la síntesis anterior se cancela al instante.
- **Más hilos para el motor ONNX** (2 → 4).
- **Cambio de voz más seguro** durante la reproducción (se detiene la síntesis en curso antes de cargar la otra voz).
- Se instala **encima de la v2.0 sin perder tu biblioteca ni tu progreso** (misma firma).
- Nota: en Ajustes la app todavía muestra "2.0"; la próxima compilación actualizará el número interno.

## v2.0.0 — Motor TTS neuronal offline

Voces neuronales mexicanas offline (Claudia y Aldo, Piper VITS + sherpa-onnx), soporte PDF / EPUB / TXT, modo baja
visión y temporizador de apagado. Detalles en [RELEASE_NOTES.md](RELEASE_NOTES.md).
