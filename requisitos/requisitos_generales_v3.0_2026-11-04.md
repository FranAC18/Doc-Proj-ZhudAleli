---
titulo: Requisitos generales: acceso y datos consolidados
version: "3.0"
fecha: 2026-11-04
autor: Codex por instrucción del tesista
estado: preparado-para-revision-academica
aprobacion_regla_ferias: aprobada-por-tesista
aprobacion_limite_otp: aprobada-por-tesista
validacion_organizacional: pendiente
publicacion: pendiente-de-revision-academica
---

# Requisitos generales: acceso y datos consolidados

Esta edición consolida el alcance afectado por el diseño de datos; reemplaza los criterios incompatibles de la edición previa, conserva IDs, estimaciones, prioridades, fechas y estados. Los requisitos no afectados mantienen sus fuentes y evidencia. No acredita validación organizacional nueva ni implementación integral.

Referencia única de reglas, entidades y pruebas: [diseño de datos v2.2](../arquitectura/diseno_base_datos_v2.2_2026-10-30.md). Los códigos C01–C18 son reglas de esta revisión, no requisitos nuevos; DB-01–DB-20 son casos definidos, no pruebas ejecutadas.

| ID | Reglas | Criterio vigente de esta revisión |
|---|---|---|
| RF-VEN-001 | C01-C03, C14-C15 | Venta pagada antes de entrega; distinguir contexto feria/individual y origen individual/compartido. Dueña, vendedora y registradora diferentes; Superadministradora no vende. |
| RF-VEN-002 | C01, C15 | Sin crédito al comprador. Resumen de feria sin datos de cliente obligatorios y nota opcional; precio, base y política históricos por línea. |
| RF-VEN-007 | C01 | Venta institucional identificada, pago completo antes de entregar y sin excedente individual; la prohibición de venta personal incluye a Superadministración. |
| RF-CXC-001 | C01, C04-C05 | Custodia sin deuda. Base acumulada visible y obligación interna al cierre del periodo, con fuente por venta o resolución de faltante. No crédito externo. |
| RF-CXC-002 | C04-C05 | Entregas de dinero durante jornada o al final, aplicadas una sola vez al periodo y liquidación. Abonos internos sin duplicar cobro ni saldo. |
| RF-CXC-003 | C07-C12 | Conciliación de cancelaciones, devoluciones, sobrepagos y faltantes; autorización separada de ejecución. Defecto de fabricación a cargo de asociación sin recuperar excedente de socia. |
| RF-ACC-005 | C13 | Superadministradora ejecuta, aprueba y sustituye cargos sin permiso previo; no vende personalmente. Actor y autoridad auditados. Concesión/revocación conserva D19. |
| RF-TRA-002 | C16 | Secado de un solo acopio, consumos efectivos, lote húmedo/seco y linaje conservado. |
| RF-TRA-003 | C16-C17 | Transformación por receta autorizada o kit por variante, referencia 50 L y salida real separada. Fórmula secreta de shampoo no se almacena. |
| RF-TRA-004 | C16-C17 | Lotes y consumos conservan origen; unidades compatibles, etiqueta oficial del kit sin fórmula secreta. |
| RF-TRA-005 | C16 | Salida de venta por lote y presentación permite reconstruir acopio o kit, sin ciclos ni origen inventado. |
| RF-INV-003 | C01-C03 | Entrega en custodia conserva lote, presentación, titular, feria y condición. No crea deuda ni venta. |
| RF-INV-004 | C05, C14 | Conciliar stock físico, capturas y dinero al cierre; provisional compartido offline conserva diferencias hasta resolución, sin stock confirmado negativo. |
| RF-INV-005 | C08, C12, C14 | Retorno segregado; faltante solo causa cargo tras responsabilidad decidida; transferencias y correcciones auditadas, sin borrar hechos. |
| RF-ASI-003 | C13 | Cargo competente o sustitución por Superadministradora decide con actor real, motivo y evidencia; no suplantar autoridad ajena. |
| RF-ASI-006 | C13 | Justificaciones e impugnaciones conservan su revisión y evidencia; Superadministradora puede sustituir la decisión y deja auditoría. |
| RF-ASI-007 | C13 | Secretaria o Superadministradora opera fases QR; vigencia y correcciones auditadas, tokens protegidos. |
| RF-VEN-006 | C03, C06, C18 | Repartir solo fondo compartido: proporcional a ventas compartidas por vendedora o montos negociados. Excedente individual de dueña excluido; suma exacta al cierre. |
| RF-VEN-009 | C06, C18 | Cuotas por socia y versión, acuerdo y pago separados; cambios exigen nuevas aceptaciones. Redondeo por restos y desempate por ID de asignación. Sin pago duplicado. |

Catálogo completo no afectado: [base v2.3](requisitos_generales_v2.3_2026-10-28.md). RF-ACC-005 conserva estado propuesto. No se cancela CXC: mantiene rendición interna.


## Regla de feria aprobada por el tesista — validación organizacional pendiente

El tesista aprobó esta dirección de negocio el 2026-11-01. En modo ordinario, la feria trabaja con productos de lotes que salen de la fábrica. Una sola opción de la Superadministradora habilita o deshabilita juntas la recepción individual y la venta individual de productos aportados por socias. La Superadministradora configura la opción, pero no vende.

Únicamente se reparte la ganancia neta conjunta de la feria, en partes iguales entre sus encargadas; no se divide el total recaudado ni se atribuye el resultado por titular individual:

```text
ganancia distribuible = total recaudado
                        - suma del valor base correspondiente a las cantidades vendidas
                        - gastos registrados para esa feria
```

La regla afecta RF-INV-003, RF-VEN-001, RF-VEN-006 y RF-CXC-003, además de P-07. La línea base confirmada de CAT-REQ-001 v1.3 permanece vigente hasta que la organización valide el cambio; no se declara implementación. El destino del importe base descontado y los detalles de configuración, lotes, saldos no positivos y centavos siguen pendientes de especificación. La aprobación se atribuye al tesista, no a la organización.

2.8 → 2.9, 2026-11-01: se registra la regla de feria aprobada por el tesista y pendiente de validación organizacional; se conserva CAT-REQ-001 como línea base.

## Control de edición

2.7 → 2.8, 2026-10-31: se registra el inicio parcial de membresías y planificación, la autorización operativa expresada por el tesista y la verificación técnica; no cambian criterios, prioridades, sprint asignado ni aprobaciones de requisitos.

2.5, 2026-10-30: consolidación solicitada por el tesista; reemplaza criterios del corte del 29/10 y las precisiones intermedias del 30/10. S1 permanece cerrado por calendario y S2 activo; ningún avance técnico se certifica por escribir esta edición. Publicación y Git documental pendientes.

## Avance técnico de esta edición 2.7

En App-zhudaleli, el commit [c9f2d6a3e0f0fa474485546075eda55e8d729592](https://github.com/FranAC18/App-zhudaleli/commit/c9f2d6a3e0f0fa474485546075eda55e8d729592), rama `feature/RF-PLA-001-actividades`, incorpora la migración `accounts.0006` con el catálogo de cargos y el historial de designaciones, operaciones transaccionales para iniciar/cerrar membresías y la primera porción del módulo `planning` con actividades, responsables y participantes. Ambas migraciones (`accounts.0006` y `planning.0001`) se aplicaron en `zhud_aleli_dev`.

Verificación: 68 pruebas PostgreSQL, Ruff, `manage.py check`, `makemigrations --check --dry-run` y `git diff --cached --check` correctos. El esquema de desarrollo tiene 19 tablas base y 22 migraciones aplicadas; el catálogo contiene tres cargos y aún no hay designaciones activas. La evidencia UI comprobó los anchos 360, 375, 768, 1280 y 1440 px, navegación por teclado y contraste AA. No se cargaron identidades reales.

El tesista indicó que Presidenta, Tesorera y Secretaria pueden administrar periodos de membresía y crear/editar actividades. Esta instrucción delimita la autorización para la porción de código; no se presenta como validación organizacional directa ni modifica la línea base de requisitos. En el código, las tres operaciones requieren una designación vigente registrada para la cuenta.

RF-ACC-002 queda parcial: se pueden iniciar/cerrar periodos de socias con cuentas ya existentes; crear cuentas, activar/desactivar accesos y administrar designaciones siguen pendientes. RF-PLA-001 queda parcial: se pueden crear/editar actividades básicas con fecha, lugar, responsable, participantes y estado; las instancias recurrentes y el motivo de cancelación indicado en los casos de uso requieren completar su definición. RF-ACC-003 y RF-ACC-005 no reciben alcance nuevo. `SB-S2-03` y `SB-S3-01` siguen parciales; `SB-S2-02` permanece abierto, Sprint 2 sigue activo y `SB-S2-05` conserva su estado parcial. No se cambia sprint asignado, prioridad ni aprobación.

La base local tiene cero designaciones activas; la pantalla de asignación de cargos y los datos de las incumbentes reales no forman parte de esta entrega. Por ello, las cuentas reales de la Directiva aún no pueden ejercer estas operaciones hasta registrar sus designaciones. Véanse el [[../../docs/evidence/requirements/2026-10-30-permisos-directiva-membresias-planificacion|registro de autorización]], el [[../../docs/evidence/architecture/2026-10-30-planificacion-backend/implementacion|resultado técnico]] y el [[../../docs/bitacora/checkpoints/2026-10-31-planificacion-y-membresias|checkpoint]].

## Actualización de acceso multicanal — 2026-11-04

La especificación vigente es [SPEC-003](../../specs/003-acceso-multicanal/spec.md). Esta edición registra la decisión del tesista de limitar `CA-ACC-006-03` a un máximo de 3 solicitudes por cuenta por hora. No cambia los criterios restantes ni el estado confirmado de RF-ACC-006 a RF-ACC-009.

| Requisito | Estado de implementación al 2026-11-04 |
|---|---|
| RF-ACC-006 | Parcial: ingreso OTP por correo, cooldown, máximo aprobado, límites y pruebas automatizadas. La conexión SMTP real se desconectó durante autenticación; no se verificó entrega. |
| RF-ACC-007 | Pendiente: passkeys, comprobación en dispositivos y dominio HTTPS estable. |
| RF-ACC-008 | Pendiente: flujo WhatsApp y adaptador; el proveedor, plantilla, credenciales, costo y entrega real no están configurados. |
| RF-ACC-009 | Parcial: recuperación de contraseña por correo y revocación de desafíos/sesiones; faltan los recorridos multicanal y la verificación SMTP real. |

La validación con usuarias sigue pendiente y ninguna historia ni tarea se declara terminada por este registro. Los commits, pruebas y riesgo residual están en el [[../../docs/bitacora/checkpoints/2026-11-04-sprint2-acceso-smtp|checkpoint de acceso]].

2.9 → 3.0, 2026-11-04: se incorpora el límite aprobado de RF-ACC-006 y el avance parcial verificado de acceso; los criterios no afectados y la validación organizacional pendiente se conservan.

