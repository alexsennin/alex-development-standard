# BATCH ROUTING — lotes, handoff y auditoría Git-first

**Estado:** extensión operativa opcional (no normativa). **Revisión:** 2026-12-02.  
**Norma prevalente:** [CORE](../standards/v1.3.2/CORE.md), [ORCHESTRATION](../standards/v1.3.2/ORCHESTRATION_STANDARD.md), [TASK_MANAGEMENT](../standards/v1.3.2/TASK_MANAGEMENT.md), [SESSION_HANDOFF](../standards/v1.3.2/SESSION_HANDOFF.md).  
**Modelos:** [MODEL_PROFILE](MODEL_PROFILE.md). **Varios agentes:** [COLLABORATION](COLLABORATION.md). **Instrucciones cortas:** [PLANIFICA](../templates/PLANIFICA.md) · [CONTINUA](../templates/CONTINUA.md) · [AUDITA](../templates/AUDITA.md) · [CIERRA](../templates/CIERRA.md).

## Objetivo

Quien planifica (cualquier agente, con la instrucción «planifica») revisa el backlog, agrupa tareas compatibles en lotes, **recomienda un modelo y un nivel por lote** (tarjeta para el usuario) y entrega un **prompt neutral** que cualquier agente puede ejecutar. El constructor publica rama, PR y evidencia en GitHub; el auditor revisa **desde GitHub**, no desde el relato del constructor. No requiere archivos nuevos por lote.

## Tarjeta vs. prompt copiable

| Tarjeta (sólo usuario, nunca al ejecutor) | Prompt copiable (neutral) |
| --- | --- |
| Lote, objetivo, tareas | Repositorio, rama base, tareas/IDs, objetivo |
| Modelo + nivel recomendados, alternativa, motivo, confianza | Contexto, contratos, dependencias, límites, autorización |
| Recomendación separada para la auditoría | Aceptación, pruebas esperadas, forma de entrega |
| Riesgos y lugar de ejecución elegido | **Sin** nombres de modelo, proveedor, IDE ni plataforma |

El formato de la tarjeta está en [MODEL_PROFILE](MODEL_PROFILE.md#recomendación-por-lote-tarjeta-para-la-persona-usuaria).

## Algoritmo de preparación de lotes

1. Leer `AGENTS.md`, `PRODUCT_STRATEGY.md` si existe, `project-methodology/TODO.md` y estado vigente. No duplicar tareas.
2. Clasificar cada tarea por modo, nivel 1–4 y capacidad. Verificar dependencias, autorización, archivos/contratos compartidos y pruebas.
3. Ordenar por resultado operativo y dependencias. Separar análisis EXPERT si falta contrato o fórmula clara.
4. Agrupar **3–6 tareas** (hasta 10 si son pequeñas e independientes) con un objetivo verificable por lote. Si sólo algunas tareas exigen un escalón superior de la [escalera de costo](MODEL_PROFILE.md#escalera-de-costo), dividir el lote para que las simples vayan al modelo económico.
5. Emitir la tarjeta por lote (modelo + nivel, alternativa en el otro entorno) e indicar qué lotes pueden ir en paralelo según [COLLABORATION](COLLABORATION.md).
6. La persona usuaria autoriza uno o varios lotes y decide dónde ejecutarlos.
7. El constructor marca las tareas como «en curso — [agente]» en `TODO.md`, trabaja en la rama `batch/<ID>` y completa el lote sin aprobación rutinaria entre microtareas. **Al terminar cada tarea: prueba, commit, push y estado actualizado**, para que otro agente pueda retomar con «continúa». Si una tarea se bloquea, documenta la causa y sigue sólo con las independientes y seguras.
8. CHECK proporcional; registrar en los archivos ARC existentes el lote, estado **pendiente de auditoría**, rama, SHAs, pruebas y bloqueos. Abrir el **PR** contra la rama base en cuanto exista el primer commit y mantener en su descripción el estado de cada tarea. Si no hay evidencia publicada, declarar «No publicado / no verificable en GitHub» y entregar handoff proporcional.
9. El auditor revisa el PR: diff, commits, contratos y pruebas. Dicta APROBADA / CORRECCIONES / BLOQUEADA por tarea, actualiza el seguimiento y deja la revisión en el PR.
10. Correcciones acotadas vuelven al mismo constructor y a la misma rama. Dos intentos sin progreso → replanificar o elevar.

**Paradas obligatorias:** cambio material de alcance o contrato, migraciones no previstas, permisos/secretos/auth, dinero o datos productivos, operación destructiva, Producción o falta de reversión segura. Un lote no autoriza RELEASE ni tareas adicionales.

## Plantilla A — prompt de ejecución (copiar sólo este bloque)

```text
ARC — LOTE DE EJECUCIÓN
Lote: [BATCH_ID]
Repositorio: [REPO]
Rama base autorizada: [BRANCH/REF]  →  rama de trabajo: batch/[BATCH_ID]
Tareas: [IDs]
Objetivo: [resultado observable]

Consulta AGENTS.md y los archivos de seguimiento pertinentes del repositorio.
Marca las tareas como en curso a tu nombre en TODO.md antes de editar.
Trabaja exclusivamente en las tareas identificadas y respeta sus contratos,
dependencias, límites y criterios de aceptación.

Plan de ejecución: [pasos ordenados y relaciones]
Archivos/contratos relevantes: [referencias exactas]
No modificar: [alcances fuera de autorización]
Criterios de aceptación: [por tarea y del conjunto]
Pruebas esperadas: [comandos/casos, datos ficticios y resultados]

Ejecuta las tareas compatibles sin pedir confirmación rutinaria entre ellas;
verifica cada resultado y corrige dentro del alcance. Si una tarea se bloquea
o aparecen hechos incompatibles con el plan, detén sólo esa parte, registra
evidencia y continúa con trabajo independiente y seguro. Nunca extrapoles
autorización a datos productivos, operaciones destructivas, migraciones o
despliegue.

Al terminar cada tarea: pruébala, haz commit y push de batch/[BATCH_ID] y
actualiza su estado en TODO.md y en el PR (ábrelo contra la rama base con el
primer commit). Así otro agente puede retomar el lote si esta sesión termina.
Al cerrar: registra el estado real de cada tarea (pendiente de auditoría),
pruebas ejecutadas y omitidas y bloqueos; completa el PR con problema,
comportamiento final, validación y límites. No consideres aprobada
una tarea sólo por haberla implementado. Termina con «PROMPT DE AUDITORÍA»
breve que indique el número de PR. Si no pudiste publicar, dilo y adjunta
el handoff proporcional de ARC.
```

## Plantilla B — retorno Git-first (predeterminada)

**GitHub remoto es la fuente única de verdad compartida.** Los archivos locales son espacio de trabajo y los chats no conservan estado autoritativo. Publicar en GitHub **no equivale** a desplegar ni lo autoriza.

### B1. Prompt breve de auditoría

En proyectos con las plantillas instaladas basta escribir «audita el PR #N» ([AUDITA](../templates/AUDITA.md)). Sin plantillas:

```text
ARC — REVISIÓN DE LOTE
Revisa el PR [#N] (lote [BATCH_ID], rama batch/[BATCH_ID]) del repositorio
[REPO] usando el estado y la evidencia publicados. Comprueba cambios y
pruebas, dicta el estado de cada tarea, deja la revisión en el PR y
actualiza el seguimiento conforme a ARC. Prepara correcciones o el
siguiente paso según el resultado.
```

Con un único lote pendiente y sin ambigüedad basta: «Revisa el PR pendiente de auditoría conforme a ARC». Con varios candidatos, usar siempre número de PR.

### B2. Excepción: sin evidencia remota verificable

Si sólo hay cambios locales, commits sin push o remoto inaccesible, decirlo **explícitamente**, no declarar el lote listo para auditoría remota ni inventar SHAs, y entregar el handoff de [SESSION_HANDOFF.md](../standards/v1.3.2/SESSION_HANDOFF.md). El auditor sólo evalúa lo que puede acceder.

### B3. Regla de auditoría

Comprobar **la versión exacta** (commits/diff del PR) y ejecutar o contrastar pruebas cuando haya acceso. No aprobar por un «completado» del constructor. No hacer merge ni RELEASE sin autorización explícita de la persona usuaria.

## Pruebas de eficiencia

Medir por lote: tareas **aprobadas**, reintentos, minutos hasta aprobación, cuota observable antes/después y defectos posteriores. Los resultados de cuota no son comparables entre suscripciones. Cambiar modelos sin modificar los prompts ni el estándar.

## Límites y compatibilidad

- Sin segundo sistema de tickets: `TODO.md` o el tablero existente conserva IDs/estados; `PROJECT_STATE.md` resume el siguiente paso; `DECISIONS.md` registra decisiones duraderas. El PR es la unidad de auditoría, no un tablero paralelo.
- Implementación ≠ auditoría; commit ≠ push; push ≠ merge; merge ≠ despliegue.
- Una tarjeta no sustituye autorización, control de acceso ni revisión independiente requerida por el nivel.
