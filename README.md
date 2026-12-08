# AVSF Control de Costos — Portable para Windows

Versión portable de **AVSF Control de Costos** (v0.6.4): no requiere instalación.
Incluye el cliente Electron, PHP portable, la API local y una base SQLite vacía.

## Descargar

Descarga el archivo `AVSF-Control-de-Costos-Portable.zip` desde la pestaña
[Releases](../../releases) y extrae su contenido.

## Uso

1. Extrae el ZIP en una carpeta.
2. Ejecuta `INICIAR.bat` o directamente `AVSF Control de Costos.exe`.
   - La app inicia automáticamente su servidor local en `http://127.0.0.1:8081/api`.
   - No hay que configurar dominios ni servidores remotos.
3. Inicia sesión con los usuarios iniciales:
   - Si es tu primer acceso, la app te pedirá cambiar la contraseña inicial.
   - Tras guardarla, vuelve al login e ingresa con la **nueva** contraseña.

| Correo | Contraseña |
|---|---|
| admin@avsf.mx | Avsf2026! |
| captura1@avsf.mx | Avsf2026! |
| captura2@avsf.mx | Avsf2026! |

La app puede cambiar la contraseña en el primer acceso.

## Datos incluidos

La base viene sin datos de negocio: no hay ranchos, gastos ni ventas.
Sí incluye usuarios, categorías, partidas y presupuestos iniciales para empezar a capturar.

También puedes usar la opción **Administración → Limpiar datos** para borrar
cualquier dato de prueba que hayas capturado.

## Contenido del paquete

- `AVSF Control de Costos.exe` — cliente portable.
- `php/` — PHP portable (sin instalación).
- `api/` — API local y base SQLite.
- `INICIAR.bat` — arranca la API y abre la app.
- `LEEME.txt` — instrucciones rápidas.

## Notas

- La API local usa `127.0.0.1:8081`. Si ese puerto está ocupado, cierra el programa que lo usa.
- Catálogo con selectores de presupuesto y ubicación; plantilla base en Ubicaciones para autocompletar ranchos nuevos.
- Apartado **Impresión de Excel** con vista previa, impresión y descarga.
- Login con botón para mostrar contraseña y selector de usuarios recordados.
- Si prefieres una API remota, en el login abre **Configuración del servidor** y escribe su URL.
- Los binarios se publican como asset de un Release para evitar límites de tamaño de Git.

## Licencia

Uso interno para Agrícola Vita Santa Fe. No incluir secretos ni datos reales en el repositorio.
