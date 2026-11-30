# Newsletters de LOVI.ai (envío con GMass desde Gmail)

Este repositorio guarda las **imágenes** y las **plantillas HTML** de las newsletters.
Las imágenes se publican con GitHub Pages para que Gmail pueda mostrarlas.

## Estructura
```
imagenes/
  comunes/                          logotipos y tick (se reutilizan siempre)
  2026-11-historial-unificado/      imágenes de esta newsletter
plantillas/
  2026-11-historial-unificado.html  correo listo para copiar y pegar en Gmail
```

## Puesta en marcha (una sola vez, lo hace quien administra la cuenta)
1. Crea el repositorio **público** llamado `newsletter-lovi` (en tu cuenta o en la organización de LOVI).
2. Sube el contenido de esta carpeta ("Add file" > "Upload files").
3. Ve a **Settings > Pages**. En "Build and deployment", elige "Deploy from a branch", rama `main`, carpeta `/ (root)`. Guarda.
4. Espera unos minutos. Abre en el navegador:
   `https://TU-ORGANIZACION.github.io/newsletter-lovi/imagenes/comunes/tick.png`
   Si ves el tick, la publicación funciona.
5. En **Settings > Collaborators** (o en la organización, **People**) invita al equipo con el rol **Write**.

## Importante
- El repositorio es **público**: sube solo logotipos y capturas **anonimizadas**. Nunca datos reales de clientes.
- En las plantillas, `TU-ORGANIZACION` es un marcador. Reemplázalo por el nombre real de la organización o usuario
  (busca y reemplaza en el HTML antes de usarlo).

## Cómo hacer una newsletter nueva
1. Crea una carpeta nueva dentro de `imagenes/`, con fecha y tema: `2026-12-tema/`.
2. Sube allí las imágenes (arrastrando, en "Add file" > "Upload files").
3. Copia `plantillas/2026-11-historial-unificado.html` a `plantillas/2026-12-tema.html` y cambia los textos y los nombres de las imágenes.
4. Ábrelo en Chrome, selecciona todo (Ctrl+A), copia (Ctrl+C) y pega en el redactor de Gmail.
5. En GMass activa el enlace de baja, envíate una prueba y míralo en móvil y en Outlook.

## Reglas para no romper correos ya enviados
- **No borres ni reemplaces** una imagen que ya se ha enviado en un correo: quien lo reabra verá el cambio.
- Si hay que corregir una imagen, súbela con **otro nombre** o en una carpeta nueva.
- Los cambios tardan unos minutos en verse en GitHub Pages.
- Cada cambio queda en el historial del repositorio, así que se puede volver a una versión anterior.
