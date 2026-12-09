# Historial de cambios

## v2.1.0 — Carpetas, nuevo diseño y correcciones

- **Biblioteca por carpetas:** eliges `Documents/Novelas` una sola vez y navegas las subcarpetas dentro de la app
  (botón ← o Atrás). Ya no aparece el aviso de permiso de Android cada vez que cambias de novela.
- **Nuevo diseño oscuro:** botones tipo píldora sin bordes neón, cian solo para el progreso, portada de relleno
  para libros sin portada, botones de 48 dp más fáciles de tocar.
- **Volver a la novela que suena** muestra dónde vas sin cortar ni reiniciar el audio.
- **Corregido:** el progreso dejaba de guardarse tras reabrir la app; los PDF hacían pausas a media oración al
  cambiar de página; los TXT leían en voz alta los números de página; títulos sin pausa en TXT.
- **Lista de voces más limpia:** solo español y sin las voces que requieren internet.
- El aviso de batería ahora se pospone 7 días con "Más tarde".
- Se instala encima de la v2.0.x sin perder biblioteca ni progreso (misma firma). En un PDF/TXT ya empezado, el
  punto de lectura puede moverse unos párrafos porque cambió cómo se dividen.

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
