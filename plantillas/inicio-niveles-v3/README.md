# Plantilla inicio niveles v3

Aprobada por Deni el 22 de diciembre de 2026.

## Preview
- `preview-escritorio.png`
- `preview-movil.png`

Las previews quedan en la copia local de trabajo. En GitHub se guardan este README y `snippet.md`, sin datos privados.

## Componentes
- Inicio compacto: hero corto + examen de nivel + 6 tarjetas A1-C2.
- Paleta: azul marino, blanco y rojo. Patrón de puntos sutil (dot grid) y círculo decorativo en cada tarjeta.
- Barra de avance real por nivel: unidades hechas / total y porcentaje, desde el progreso guardado. Conteos: A1 23, A2 19, B1 14, B2 9, C1 7, C2 8. Total 80.
- Sin botones Aprender / Vocabulario / Practicar / Call center en el inicio. Ese contenido sigue en menú lateral y secciones actuales.
- Temas y tópicos inferiores en acordeones expandibles, cerrados por defecto, máximo 2 abiertos a la vez, con `aria-expanded`, `aria-controls` y foco de teclado.
- Al abrir un nivel, sus temas reales del Curso A1-C2 quedan en acordeón abierto por ser lo principal.
- Botón «← Volver» fijo arriba a la derecha en nivel, lección y examen de nivel.
- ES/EN y modo oscuro por el sistema existente.

## Reutilizar
Ver `snippet.md`: CSS completo, JS de tarjetas/acordeones y ejemplo de uso en `vHome()`.
