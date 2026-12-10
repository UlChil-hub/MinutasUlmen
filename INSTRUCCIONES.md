# Web de minutas semanales

Página en HTML que muestra las minutas (archivos Word) ordenadas por semana.
Quien tenga el link ve la última minuta al entrar y puede abrir cualquier semana anterior.

## Archivos

```
minutas-web/
├── index.html      ← la página (no hace falta tocarla)
└── minutas/        ← aquí van los Word, uno por reunión
```

## Cómo nombrar cada minuta

El nombre **debe empezar con la fecha de la reunión** en formato `AAAA-MM-DD`:

| Nombre del archivo | Se muestra como |
|---|---|
| `2026-12-07.docx` | Semana 50 · 7 al 13 de diciembre |
| `2026-12-14 - Cierre de año.docx` | Semana 51 · 14 al 20 de diciembre · Cierre de año |

Lo que pongas después de la fecha aparece como subtítulo.

---

## Publicarla gratis en GitHub Pages (una sola vez, ~10 minutos)

1. Crea una cuenta en https://github.com (si no tienes).
2. Haz clic en **New repository**. Ponle un nombre, por ejemplo `minutas`, y márcalo como **Public**.
3. En el repositorio nuevo, haz clic en **Add file → Upload files** y arrastra
   `index.html` y la carpeta `minutas` completa. Luego haz clic en **Commit changes**.
4. Ve a **Settings → Pages**. En *Branch* elige `main` y `/ (root)`, y haz clic en **Save**.
5. Espera 1 o 2 minutos. Tu link será:

   **`https://TU-USUARIO.github.io/minutas/`**

   Ese es el link que compartes con todos, una sola vez.

> La página detecta sola en qué repositorio está. No hay que configurar nada.

## Subir la minuta de cada semana (1 minuto)

1. Entra a tu repositorio en github.com y abre la carpeta **minutas**.
2. Haz clic en **Add file → Upload files**.
3. Arrastra el Word (por ejemplo `2026-12-14.docx`) y haz clic en **Commit changes**.

En 1 o 2 minutos aparece en la web. Nadie tiene que hacer nada más: el link es siempre el mismo.

Para corregir una minuta, sube un archivo con el mismo nombre y reemplaza al anterior.
Para borrarla, ábrela en GitHub, entra al menú **⋯** y elige **Delete file**.

## Importante sobre la privacidad

En el plan gratuito de GitHub, GitHub Pages solo funciona con repositorios **públicos**.
Cualquiera que tenga el link, o que encuentre el repositorio, puede leer las minutas.
Si hay información confidencial, conviene usar otro hosting con contraseña.

## Otros hostings (Netlify, servidor propio, etc.)

Fuera de GitHub, la página no puede leer sola el contenido de la carpeta.
En ese caso, crea el archivo `minutas/lista.json` con los nombres de los archivos:

```json
["2026-12-07.docx", "2026-11-30.docx"]
```

## Detalles

- Los `.docx` se muestran en pantalla. Los `.doc` (Word antiguo) y los `.pdf` solo tienen botón de descarga.
- Cada semana tiene su propio link (botón **Copiar link**), por si quieres mandar una minuta en particular.
- Para cambiar el título de la página, edita `title` en la sección `CONFIG` de `index.html`.
