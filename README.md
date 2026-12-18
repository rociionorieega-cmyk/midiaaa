# Mi Día · front de demostración

Este proyecto abre directamente en **Hoy**. Usa ejemplos inventados. Las tareas y demás cambios se guardan solo en el navegador; no hay inicio de sesión, sincronización, base de datos, claves ni variables de entorno.

## Subir a otro Vercel

1. Descomprime el ZIP.
2. En esa carpeta, ejecuta `npx vercel login` con la cuenta destino y luego `npx vercel deploy`. Elige el equipo correcto y crea un proyecto nuevo. Para publicar en su dominio definitivo, ejecuta `npx vercel deploy --prod` después de comprobar la vista previa.
3. Si prefieres importar desde la web, sube esta carpeta a un repositorio nuevo y privado, abre https://vercel.com/new, elige **Import Git Repository** y conecta el GitHub que tiene acceso a ese repo. Vercel debe tener permiso sobre ese repo. El proyecto incluye la configuración Vite y no necesita variables de entorno. No importes el repo original para esta demo: conserva conexiones y configuración privada.

Build local: `npm ci` y `npm run build` con Node 22. La salida se genera en `dist/`.

Se han excluido el historial Git, la configuración privada del original, las credenciales, la conexión con Supabase y los datos iniciales originales. No se incluye una imagen de plantilla sin referencias en la aplicación.
