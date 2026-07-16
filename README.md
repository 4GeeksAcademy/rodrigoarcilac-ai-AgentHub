# AgentHub Admin Prototipo

Prototipo frontend de alta fidelidad para el panel interno de AgentHub.

## Stack

- HTML unico en `index.html`
- Tailwind CSS via CDN
- JavaScript Vanilla
- Persistencia de tema (claro/oscuro) con `localStorage`

## Secciones incluidas

- Dashboard con KPIs y area de actividad semanal
- Gestion de usuarios con tabla, dropdown de acciones y modal de detalle
- Gestion de agentes con acordeon de skills y modal de configuracion de prompt
- Catalogo de skills con bloque informativo, contador de uso y modal tecnico
- Contrataciones con tabla y modal de desglose de costos
- Log de errores con niveles de severidad, modal de stack trace y opcion de resolver

## Interacciones clave

- Sidebar persistente y navegacion SPA entre 6 vistas
- Dropdowns contextuales con cierre por click fuera y apertura unica
- Modales con cierre por boton, backdrop y tecla `Esc`
- Transiciones suaves en tarjetas, acordeones y cambios de estado
- Toggle global de tema con persistencia entre recargas

## Como ejecutar

1. Abre la carpeta del proyecto en VS Code.
2. Inicia un servidor estatico (por ejemplo Live Server).
3. Abre `index.html` en el navegador desde ese servidor local.

## Notas

- El proyecto esta preparado como prototipo sin backend.
- Los datos son mock hardcodeados para validar UX, arquitectura visual y flujos de administracion.