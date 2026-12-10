---
version: "5.16"
fecha: 2026-11-06
autor: Codex por instrucción del tesista
estado: preparado-para-revision-academica
validacion_organizacional: pendiente
publicacion: pendiente-de-revision-academica
---

# Control de cambios 5.16

## Actualización de Sprint 2 para revisión — 2026-11-06

El tesista confirma que la versión local de App-zhudaleli funciona y que el envío SMTP de Gmail está operativo. El código está integrado en `main`, commit [`4a5c47a9edbcddef6f87ccb08759fe3b7516dc1d`](https://github.com/FranAC18/App-zhudaleli/commit/4a5c47a9edbcddef6f87ccb08759fe3b7516dc1d), mediante el [PR #9](https://github.com/FranAC18/App-zhudaleli/pull/9). Esta actualización documenta la confirmación del tesista; no afirma pruebas académicas, validación organizacional ni despliegue.

## Archivos actualizados

- `documentacion/README.md`, edición 5.16: registra el estado actual y enlaza el backlog actualizado.
- `documentacion/sprints/sprint_backlog_v2.4_2026-11-06.md`: actualiza el estado de las tareas de Sprint 2, la integración en `main`, la confirmación local de SMTP y los pasos de despliegue. Conserva el contenido histórico de la v2.3.

## Estado y límites

- Las nueve tareas que permanecen en Sprint 2 figuran completadas en el gestor local; el sprint continúa abierto hasta el despliegue y la comprobación del entorno final.
- `SB-S2-08` y `HU-ACC-012` de WhatsApp se difieren al backlog por decisión del tesista. No se atribuye proveedor ni envío real.
- Falta desplegar `main`, configurar PostgreSQL, almacenamiento privado y SMTP, aplicar migraciones, verificar dominio HTTPS/CSRF y registrar los resultados del recorrido.
- La comprobación de passkeys con dominio HTTPS y dispositivos compatibles se realizará tras el despliegue.
- Esta edición está preparada para revisión académica. No se ha transferido al repositorio documental del docente ni se ha registrado una revisión o aprobación académica.

5.15 → 5.16, 2026-11-06: se actualiza el corte histórico de SMTP y acceso de Sprint 2 según la integración en `main` y la validación local confirmada por el tesista. No se cambian requisitos ni criterios de aceptación.

