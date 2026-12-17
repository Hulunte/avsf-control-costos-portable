# AVSF — Control de Costos Agrícolas (v0.6.5)

Aplicación de escritorio (Windows) + API para **Agrícola Vita Santa Fe**: captura de
catálogo, gastos, ventas y personal por rancho, con resumen de costos/rentabilidad que
replica la lógica de la plantilla `AVSF - Control de Costos.xlsx`.

**Estado actual: Fase 6 completa y verificada localmente. Falta el despliegue en
producción (Mexiserver) — el usuario aún no entrega credenciales.**

## ⚠️ LEER PRIMERO (orden para una IA o persona nueva)
1. `docs/PROGRESS.md` — qué se ha hecho por fase y cómo verificar (incluye lecciones/errores).
2. `docs/PROJECT_CONTEXT.md` — qué es el proyecto, reglas y límites del hosting.
3. `docs/ARCHITECTURE.md` — componentes y flujos (cliente Electron ↔ API PHP).
4. `docs/API_CONTRACT.md` — endpoints, payloads y reglas (atribución, versiones).
5. `docs/FINANCE_API_CONTRACT.md` — contrato del modelo financiero v0.4.0.
6. `docs/DECISIONS.md` — ADRs 001–020 (por qué se hizo así; NO deshacer sin leer).
7. `docs/referencia-excel.md` — fórmulas reales extraídas de la plantilla Excel.
8. `PROMPT_IMPLEMENTACION.md` (raíz) — pedido original del cliente.

No hace falta re-analizar el Excel ni redescubrir el entorno: todo está en esos archivos.

## Estructura
```
App/
├── client/            Cliente Electron 44 + React 19 (electron-vite) — v0.6.5
│   ├── src/main/      proceso principal (ventana, IPC, CSP, candado de instancia)
│   ├── src/preload/   puente contextBridge (window.avsf.*)
│   ├── src/renderer/  React: perfiles, presupuestos, compras, catálogos y reportes
│   ├── dist/          build empaquetado NSIS
│   └── tests/         finanzas, gráficas, Excel, wiring API e integración
├── api/               API PHP 8 sin framework (sin Composer)
│   ├── public/        raíz web (router index.php + .htaccess)
│   ├── src/           núcleo, controladores (incl. Actor.php para atribución)
│   ├── sql/           schema.mysql.sql (producción) y schema.sqlite.sql (dev)
│   ├── scripts/       seed-db.php (SOLO dev), migrate-finance.php (idempotente)
│   └── tests/         finance.mjs (14 bloques) + demo-seed.mjs
├── docs/              Context Continuity Kit (todo el contexto del proyecto)
├── scripts/           DEPLOY.md (paso a paso Mexiserver), extraer_excel.py,
│                      backup-db.sh
├── INICIAR-PRUEBA-LOCAL.bat   ← el usuario prueba la app con doble clic
└── AVSF - Control de Costos.xlsx (plantilla fuente, en la carpeta PADRE)
```

## Entorno local de desarrollo (esta máquina)
- **PHP portable**: `C:\Users\alanr\php-portable\php.exe` (8.4, con pdo_sqlite y pdo_mysql).
  En git-bash: `"$HOME/php-portable/php.exe"`.
- **Node**: disponible en PATH (`npm`, `node`).
- **Python3**: tiene openpyxl (para `scripts/extraer_excel.py`).
- **Puertos**: API dev en `127.0.0.1:8081`; vista web del renderer en `localhost:5173`
  (`npm run web` en client/).
- **BD dev**: SQLite `api/data/dev.sqlite`. `api/.env` apunta a ella (gitignored).

## Comandos habituales
```bash
cd api
php scripts/seed-db.php                       # recrea BD dev desde cero (borra datos)
php -S 127.0.0.1:8081 -t public public/index.php   # servidor dev (el .bat ya lo hace)
node tests/smoke.mjs                          # suite financiera + perfiles aislada
node tests/demo-seed.mjs                      # seed demo idempotente y normalizado

cd client
npm run dev        # Electron en modo dev
npm run web        # renderer en navegador (para pruebas rápidas de UI)
npm run build      # compila a out/
npm test           # 108 pruebas de finanzas, gráficas, Excel, wiring, perfiles, presupuestos, partidas, compras y resumen
npm run dist       # empaqueta: dist/win-unpacked/ + Setup 0.6.5.exe (NSIS)
AVSF_API=http://127.0.0.1:8081/api AVSF_EMAIL=admin@avsf.mx AVSF_PASSWORD=... \
  node tests/test-excel-export.mjs            # integración Excel de solo lectura
```

## Usuarios de prueba (BD recién sembrada)
| Email | Rol | Clave inicial (la app pide cambiarla al 1er acceso) |
|---|---|---|
| admin@avsf.mx | administrador | [REDACTED] |
| captura1@avsf.mx | capturista | [REDACTED] |
| captura2@avsf.mx | capturista | [REDACTED] |

## Funcionalidades por versión
- **0.1.0** — Fase 1: API completa (ranchos, catálogo, gastos, ventas, personal, resumen, JWT).
- **0.2.0** — Fases 2–4: app Electron, export Excel fiel a la plantilla, gestión de
  usuarios y categorías, comparativa entre ranchos, cambio de contraseña.
- **0.3.0** — Fase 4.5: perfiles con atribución de registros ("Registrando como:",
  columna "Registró"), cierre de sesión por inactividad (5 min), apartado
  "⤓ Actualizar" (compara con GET /api/version del servidor).
- **0.4.0** — Fase 6: dos presupuestos independientes con meta 1.5×, 105 partidas,
  compras por proveedor y pago único, ámbito inmutable, dashboard/reportes aislados,
  maestro-detalle de presupuestos, catálogo de proveedores, Excel corregido y UI responsive.
- **0.5.0** — Dashboard principal vacío para reconstrucción por prioridades; se retiran
  la barra global de ámbito y el selector "Registrando como"; perfiles propios con
  nombre visible, color e imagen, y atribución siempre al usuario autenticado.
- **0.5.1** — Presupuestos separados mediante un selector Principal/Socios; solo se
  muestra el resumen del ámbito activo y la estructura se recarga sin mezclar ranchos.
- **0.5.2** — Gestión de categorías y subcategorías por elemento: alta, edición,
  disponibilidad, notas internas y desactivación, con permisos de administrador.
- **0.5.3** — Compras y gastos rediseñado: resumen compacto, filtros colapsables,
  tabla sin desplazamiento horizontal, detalle expandible, badges de pago y
  tarjetas móviles; acciones de fila en menú y búsqueda/filtros preservados.
- **0.5.4** — Resumen financiero reorganizado: utilidad neta destacada, ecuación
  ventas-costos-comisiones, indicadores compactos, resultado por cultivo sin
  duplicación y categorías ordenadas; ámbito Principal/Socios corregido.
- **0.5.5** — Dashboard mínimo con KPIs, meta, presupuesto y gráficas; auditoría
  P0/P1 corregida, bitácora real, notificaciones, accesibilidad, migraciones y
  exportación verificadas.

## Despliegue (cuando haya credenciales)
`scripts/DEPLOY.md` — crear BD en cPanel, subir `api/`, configurar `.env`, SSL,
proteger `scripts/` y `sql/`. En la app: login → ▸ Configuración del servidor → URL
de la API alojada. Ver también `docs/PROJECT_CONTEXT.md` (límites del hosting).


## v0.6.5

- Catálogo con clientes y jerarquía de productos/categorías.
- Ventas con pagos parciales, cobros pendientes y KPI en el dashboard.
- Selectores con búsqueda, IVA 16% por defecto y mejoras de interfaz.
