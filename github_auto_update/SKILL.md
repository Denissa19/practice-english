---
name: github_auto_update
description: Actualizar automaticamente en GitHub cada cambio de Practice English y pasarle a Denis el link de la web y de GitHub.
---

# Actualización automática a GitHub

Cada cambio que Denis pida en Practice English:
1. Editar el espacio `practice-english` (artifact.edit; si hay builder activo, artifact.send_input).
2. Al terminar, compartir/actualizar la web con artifact.share.
3. Exportar con artifact.export, copiar a `~/workspace/practice-english-repo/index.html`.
4. Subir con `/opt/hatch/bin/github push-files --owner Denissa19 --repo practice-english --branch main --message "<cambio>" --source-dir /home/hatch/workspace/practice-english-repo --paths-file /tmp/pe-paths.bin`
5. Pasar siempre los dos links:
   - Web: https://muse.ai/s/practice-english-vp6xioxsb4gxi9/_zPksVTolFR7wLxvGmr6mEeSSmheAI3ZWrtpf9PBV8E
   - GitHub: https://github.com/Denissa19/practice-english
6. Explicar en corto qué parte del código cambió, para que Denis aprenda a programar.

Notas: repo público Denissa19/practice-english. La app de GitHub no puede crear repos; sí puede subir archivos a repos existentes con acceso. Audios del espacio no viajan en el export HTML; no prometer que suenan desde GitHub Pages sin subir los MP3.
