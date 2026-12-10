---
version: "5.15"
fecha: 2026-11-04
autor: Codex por instrucción del tesista
estado: preparado-para-revision-academica
validacion_organizacional: pendiente
publicacion: pendiente-de-revision-academica
---

# Control de cambios 5.15

## Registro histórico 5.14 — solicitud y alcance

El tesista aprobó que el inventario de lotes de fábrica sea el modo ordinario de feria, que el acopio individual y su venta se habiliten juntos mediante una opción de la Superadministradora, y que únicamente la ganancia neta se reparta en partes iguales entre las encargadas: total recaudado menos el valor base correspondiente a las cantidades vendidas y los gastos de feria.

La regla afecta RF-INV-003, RF-VEN-001/006, RF-CXC-003, HU-INV-003/004, HU-VEN-006, HU-CXC-003, HT-PRE-003 y las tareas futuras SB-S5-02/05/06. Se publican requisitos 2.9, HU 3.4, HT 2.5, pila 2.6 y backlog 2.2 sin modificar IDs, prioridades, estimaciones, fechas ni estados de trabajo. Se sincronizaron al gestor local 9 registros, notas para SB-S5-02/05/06 y seis enlaces; la verificación confirmó que no cambiaron estados, prioridades, fechas, estimaciones, cierres de sprint ni criterios completados.

## Límites y pendientes

La aprobación se atribuye al tesista, no a la organización. CAT-REQ-001 v1.3 continúa como línea base y P-07 sigue abierto hasta validación organizacional directa. Esta publicación no acredita implementación ni validación de campo. Quedan por precisar el alcance global o por feria de la opción, la cantidad de lotes de fábrica, el tratamiento de centavos y saldos no positivos, la composición de encargadas si cambia durante la feria y el destino del importe base descontado.

La sincronización al gestor local se completó tras iniciar el servidor en `http://127.0.0.1:55478/`. La discrepancia y la evidencia interna de aprobación se conservan en el vault general. La publicación se verificará en el registro post-commit del vault.

## Actualización 5.15 — acceso multicanal y SMTP

El 2026-11-04 el tesista aprobó limitar a 3 por hora las solicitudes OTP por cuenta. Se actualizan SPEC-003, requisito RF-ACC-006, HU-ACC-010, HT-ACC-001, la pila y el backlog para reflejar el criterio y el avance parcial verificado.

En App-zhudaleli se publicaron los commits `44e356b8cb381286e30ab00b9d091f89598c52d9` (ingreso OTP, rama `feature/RF-ACC-006-ingreso-correo`) y `d1aaf588bba649f6bc931d30be5ad3d178ad238f` (invalidación de desafíos en recuperación, rama `feature/RF-ACC-009-invalidar-desafios`). Pasaron 114 pruebas de la suite completa y 6 pruebas específicas de recuperación, además de Ruff, comprobaciones de Django y migraciones sin cambios. La verificación SMTP real falló durante la autenticación; no se envió correo. El tesista confirmó que el remitente configurado es un alias autorizado. La credencial local queda pendiente de actualización y nueva comprobación.

SB-S2-06 y SB-S2-09 avanzan parcialmente; SB-S2-05 sigue parcial. Passkeys, WhatsApp, validación con usuarias y pruebas de dispositivos permanecen pendientes. Sprint 2 no se cierra. El vault queda sin commit ni publicación académica. Véase el [[../../docs/bitacora/checkpoints/2026-11-04-sprint2-acceso-smtp|checkpoint operativo]].

5.14 → 5.15, 2026-11-04: se registra el límite aprobado de OTP, los commits publicados, las verificaciones reales y el fallo SMTP sin atribuir entrega ni cierre de sprint.

