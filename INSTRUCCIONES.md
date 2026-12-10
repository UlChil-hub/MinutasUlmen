# Web de minutas semanales

**Link para compartir:** https://ulchil-hub.github.io/MinutasUlmen/

- **Cualquiera con el link** puede ver y descargar las minutas.
- **Solo los administradores** pueden subir o eliminar minutas, desde la misma página.

## Cómo funciona

| Parte | Dónde está |
|---|---|
| La página (`index.html`) | GitHub Pages, repositorio `UlChil-hub/MinutasUlmen` |
| Los archivos Word y la lista de minutas | Supabase, proyecto `MinutasUlmen` (organización Ulmen) |

## Subir la minuta de cada semana

1. Entra al link y haz clic en **Administrar** (arriba a la derecha).
2. Inicia sesión con tu correo y tu contraseña de administrador.
3. Haz clic en **Subir minuta**, elige la fecha de la reunión, un título si quieres, y el archivo Word.
4. Haz clic en **Subir**. Aparece de inmediato para todos.

Para borrar una minuta, ábrela estando con la sesión iniciada y haz clic en **Eliminar**.

## Agregar otro administrador

1. En Supabase: **Authentication → Users → Add user → Create new user**.
   Usa su correo, una contraseña y marca **Auto Confirm User**.
2. En **SQL Editor**, ejecuta (cambiando el correo):

   ```sql
   insert into public.admins (user_id)
   select id from auth.users where email = 'correo@ejemplo.com';
   ```

## Archivos aceptados

- `.docx`: se muestra en pantalla y se puede descargar.
- `.doc` (Word antiguo) y `.pdf`: solo descarga.
- Máximo 20 MB por archivo. El plan gratuito de Supabase da 1 GB en total, suficiente para miles de minutas.

## Nota sobre la clave de Supabase en `index.html`

La clave `sb_publishable_...` está a la vista en el código, y eso es normal: es una clave pública.
Quién puede subir o borrar lo controlan las reglas de seguridad (RLS) de Supabase, no la clave.
