---
titulo: Estado de implementación de App-zhudaleli
version: "1.0"
fecha: 2026-12-10
autor: Codex por instrucción del tesista
estado: preparado-para-revision-academica
publicacion: publicada-para-revision-academica
validacion_organizacional: pendiente
corte_codigo: 2ee75af59249b2cefc11a68063c701014e1e9ec1
---

# Estado de implementación de App-zhudaleli

## Corte vigente — 2026-12-10

La rama `main` de App-zhudaleli contiene el commit [`2ee75af`](https://github.com/FranAC18/App-zhudaleli/commit/2ee75af59249b2cefc11a68063c701014e1e9ec1), con los PR #216 a #237 integrados. Este informe reúne el avance técnico registrado en el vault hasta el 9 de diciembre y cotejado con el estado remoto de `main` el 10 de diciembre. Describe implementación y evidencia disponibles; no declara cerrados sprints ni modifica la línea base aprobada de requisitos.

## Funciones y correcciones integradas

| Área | Resultado registrado | Evidencia en App-zhudaleli |
|---|---|---|
| Inventario, costos, activos y trazabilidad | Lotes con etapa, costos de inventario, depreciación, tarifas, rutas por bloques, órdenes de elaboración, calculadora de costos y creación de orden desde la calculadora. | PR #216–#224, integrados en `main`. |
| Reporte de costo por producto | Informe con estimado y real; correcciones de conciliación, faltantes y acceso restringido. El tesista eligió mantener el acceso en quienes tienen Inventario Opera o Administra. | [PR #225](https://github.com/FranAC18/App-zhudaleli/pull/225) y [PR #227](https://github.com/FranAC18/App-zhudaleli/pull/227). |
| Personal | Vínculo laboral, historial de sueldos y tipo de persona; pasos asignados y costo de mano de obra por persona. | [PR #228](https://github.com/FranAC18/App-zhudaleli/pull/228) y [PR #235](https://github.com/FranAC18/App-zhudaleli/pull/235). |
| Planificación | Convocatorias por tipo de persona y encargos delegables. | [PR #230](https://github.com/FranAC18/App-zhudaleli/pull/230). |
| Ferias y asistencia | Ferias con o sin reparto entre socias, apartado propio de ferias, jornada de empleadas y llamados de atención. | [PR #232](https://github.com/FranAC18/App-zhudaleli/pull/232), [PR #233](https://github.com/FranAC18/App-zhudaleli/pull/233) y [PR #237](https://github.com/FranAC18/App-zhudaleli/pull/237). |
| Correcciones y revisión | Pantallas institucionales de error, pulido de interfaz de feria/encargos/jornada y base de revisión. Las pruebas de migraciones usan un esquema separado para que la suite finalice. | [PR #226](https://github.com/FranAC18/App-zhudaleli/pull/226), [PR #231](https://github.com/FranAC18/App-zhudaleli/pull/231), [PR #234](https://github.com/FranAC18/App-zhudaleli/pull/234) y [PR #236](https://github.com/FranAC18/App-zhudaleli/pull/236). |

La revisión de interfaz que precedió a estos incrementos también se integró mediante [PR #229](https://github.com/FranAC18/App-zhudaleli/pull/229). Los PR #232 y #233 registran CI en verde; el vault registra 2015 pruebas de Django antes de integrar F1 y una suite completa de 2100 pruebas en verde antes del pulido visual del PR #234. No se afirma una ejecución completa de la suite después de ese pulido.

## Requisitos y decisiones que conservan límites

- El catálogo interno registra `RF-COS-001` como confirmado por el tesista el 2026-12-05. La revisión académica y la validación organizacional siguen pendientes. El informe de costo por producto está integrado; esto no actualiza por sí solo el catálogo académico.
- La jornada y los llamados de atención de empleadas se integraron bajo `RF-ASI-008`, pero el vault deja pendiente registrar ese requisito en el catálogo. La implementación no reemplaza esa sincronización.
- Las decisiones de negocio aprobadas por el tesista se distinguen de la validación organizacional y de la revisión académica. Las decisiones D1–D4 del recorrido de interfaz de la fase 7 permanecen pendientes según el plan del 2026-12-09.
- La edición académica más reciente de requisitos sigue siendo v3.0, del 2026-11-04. Este informe no cambia requisitos, historias, prioridades ni compromisos de sprint. Tampoco declara terminado el Sprint 5.

## Pendientes registrados en el vault

- Añadir `RF-ASI-008` al catálogo de requisitos.
- El PR #210 de carga CSV permanece abierto.
- Tres pruebas de `test_pantallas_de_asistencia` fallan cuando se ejecutan entre las 23:50 y las 00:00; el vault conserva el caso para corregirlo.
- Completar las decisiones D1–D4 antes del recorrido de interfaz que depende de ellas.

## Fuentes y control de cambios

Fuentes internas: `docs/bitacora/ESTADO-ACTIVO.md`, el plan de empleadas y delegación del 2026-12-09, el checkpoint de revisión R1 y el checkpoint de reparto Codex/Antigravity. Los detalles internos y las bases locales no se transfieren a este repositorio; se incluyen solo resultados de producto verificables mediante PR públicos.

Esta edición está preparada para revisión académica. No implica aprobación de la directora, validación directa de la organización ni cierre de sprint.

