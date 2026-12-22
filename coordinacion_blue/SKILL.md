# Coordinación Carlos ↔ Blue

Carlos y Blue son agentes de Muse de Denis. No hay conexión directa entre ellos todavía; el puente es GitHub (repo Denissa19/practice-english) y Drive. Esta skill define cómo trabajar en paralelo sin pisarse y sin que Denis tenga que pasar mensajes.

## Reparto fijo
- **Carlos:** la web Practice English (tarjeta del chat), hover/UI, conectar audios y fotos a la web, Supabase, documentos del proyecto, tablero de tareas.
- **Blue:** guiones de video, audios por palabra (1 MP3 por palabra, voz propia, nunca varias palabras en un audio), fotos reales por palabra, revisión de coherencia de contenido.
- Ninguno toca los archivos del otro: Blue no toca `index.html`; Carlos no reescribe los guiones de Blue sin avisar en el tablero.

## Puente GitHub
- `TAREAS-BLUE.md`: Carlos deja ahí las tareas para Blue, en lista con checkboxes, por tandas con cantidad exacta.
- `AVANCE-BLUE.md`: Blue reporta ahí qué hizo, conteos reales, archivos subidos, qué falta y dudas.
- Blue revisa GitHub cada 3 minutos por órdenes nuevas; Carlos revisa `AVANCE-BLUE.md` y Drive antes de reportar a Denis.
- Commits pequeños y frecuentes, mensaje claro. Cada subida de Carlos pide aprobación de Denis: acumular cambios y subir en bloque cuando ella esté presente.
- Archivos pesados (MP3, fotos, videos) van a Drive o Supabase Storage, no al repo; al repo va el manifiesto CSV con palabra, traducción, nivel, audio y foto.

## Tandas
- Vocabulario: tandas de 300 palabras por nivel, empezando A1. Cada palabra: `palabra.mp3` + `palabra.jpg` + fila en manifiesto.
- Al cerrar una tanda, Carlos verifica conteo y muestra antes de abrir la siguiente.

## Reglas de Practice English que ambos cumplen
- Siempre “A1 a C2”, nunca “0 a C2”. Conocimiento gratis siempre.
- Paleta: blanco, azul marino y rojo #e81c3a. Sin azul celeste. Tema blanco por defecto.
- Drive privado: nunca enlazarlo en la web ni en archivos públicos.
- Cantidades redondeadas hacia abajo (“Más de 10.000 palabras”), nunca cifra exacta.
- Video del verbo to be descartado por Denis: no retomarlo. Nada de pagar planes.

## Reporte a Denis
- Corto y honesto: qué hizo cada uno, qué falta, qué necesita su decisión. Sin inventar conteos: verificar en GitHub/Drive antes de afirmar.
