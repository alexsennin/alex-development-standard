# COLLABORATION — Claude Code y Antigravity sobre los mismos repositorios

**Estado:** perfil operativo opcional (no normativo). **Revisión:** 2026-12-02.  
**Norma prevalente:** [CORE](../standards/v1.3.2/CORE.md), [GIT_WORKFLOW](../standards/v1.3.2/GIT_WORKFLOW.md), [TESTING_STANDARD](../standards/v1.3.2/TESTING_STANDARD.md).  
**Relacionados:** [MODEL_PROFILE](MODEL_PROFILE.md) · [BATCH_ROUTING](BATCH_ROUTING.md) · [plantillas](../templates/).

## Objetivo

Poder trabajar con **cualquiera de los dos agentes, alternando o en paralelo**, y cambiar de uno a otro cuando se agote una suscripción, **sin que el otro haga las cosas de forma distinta**. Para eso, todo lo que define cómo se trabaja vive en el repositorio y no en un modelo ni en un chat.

## Roles intercambiables

PLANIFICADOR, CONSTRUCTOR y AUDITOR son roles, no agentes. Cualquiera de los dos puede ocupar cualquiera de ellos en cualquier lote. La única restricción es la auditoría independiente (regla 5).

## Reglas

1. **Un solo contrato, cargado por los dos.** `AGENTS.md` en la raíz del proyecto es la única fuente de instrucciones. `CLAUDE.md` contiene sólo `@AGENTS.md`. Antigravity carga `AGENTS.md`; si su configuración exige otro archivo de reglas, ése sólo lo referencia. Al adoptar, comprobar en cada herramienta qué instrucciones cargó.
2. **El estado vive en GitHub.** Un lote = una rama `batch/<ID>` = un PR. Nada que haga falta para continuar puede quedar sólo en una conversación.
3. **Commit y push por tarea en lotes.** En las ramas `batch/<ID>`, al terminar cada tarea: prueba, commit, push y estado actualizado en el PR y en `TODO.md`. Un relevo pierde, como mucho, la tarea en curso. Esta excepción aplica sólo a ramas de lote; en rondas interactivas sigue rigiendo la consolidación en CHECK.
4. **Reclamar antes de editar.** El constructor marca la tarea en `TODO.md` como «en curso — Claude» o «en curso — Antigravity» en el primer commit de la rama. Una tarea reclamada sólo se toma por relevo explícito de la persona usuaria («continúa»).
5. **Auditoría independiente.** La auditoría la hace preferentemente el otro agente. Si sólo hay uno disponible, puede auditar con otro modelo en una conversación nueva; en nivel 3–4 el PR queda «pendiente de auditoría cruzada» y no se hace merge hasta que lo revise el otro agente. Quedarse sin cuota retrasa el merge de lo delicado; nunca rebaja controles.
6. **Un escritor por rama.** Los dos agentes nunca trabajan a la vez en la misma rama ni en los mismos archivos. En paralelo: lotes en ramas distintas que no comparten archivos; si comparten contrato o esquema, se ordenan.
7. **Mismas comprobaciones de terminado.** `AGENTS.md` lista los comandos de prueba verificados del proyecto y ambos los usan. «Terminado» significa lo mismo con cualquier modelo.
8. **Merge y Producción son de la persona usuaria.** Ningún agente hace merge a la rama principal ni despliega sin instrucción explícita («haz merge del PR #N», «cierra el día», «despliega en Producción»).

## Órdenes de publicación y despliegue

Ambos agentes interpretan igual estas órdenes; cada `AGENTS.md` las repite con el mecanismo de despliegue propio del proyecto.

| La persona usuaria dice | Qué hace el agente |
| --- | --- |
| Nada (trabajo en curso) | Commit + push **automático** a la rama de trabajo autorizada al terminar cada tarea, sin pedir confirmación |
| «publica», «sube», «haz push» | Lo mismo: commit + push a la rama autorizada, sin preguntar; nunca despliega |
| «haz merge del PR #N» | Merge a la rama indicada; no despliega |
| «cierra el día» | Audita los PR abiertos, hace merge a `main` de los aprobados según [CIERRA](../templates/CIERRA.md) y deja el estado listo para mañana; no despliega |
| **«despliega en Producción»** | Actualiza el proyecto real con lo necesario para la entrega, por el mecanismo documentado en el proyecto, y verifica después el recorrido afectado |

«Publicar» conserva el sentido de ARC: Git o artefactos, nunca Producción. Así una frase casual no puede desplegar.

## Instrucciones cortas

Las plantillas de [templates/](../templates/) se copian a `project-methodology/prompts/` de cada proyecto y `AGENTS.md` las enlaza. La persona usuaria sólo escribe:

| Escribes | El agente aplica | Para qué |
| --- | --- | --- |
| «planifica» (o pegas una lista) | `PLANIFICA.md` | Convertir actividades en lotes con modelo recomendado por lote |
| el prompt de ejecución del lote | plantilla A de BATCH_ROUTING | Construir un lote |
| «continúa» | `CONTINUA.md` | Retomar lo que dejó cualquier agente, sin rehacer lo terminado |
| «audita» / «audita el PR #N» | `AUDITA.md` | Revisar un lote publicado |
| «cierra el día» | `CIERRA.md` | Auditar, integrar en `main` y dejar el siguiente paso; después se cierra la conversación |

## Ritmo diario

Una conversación por día de trabajo. Al terminar, «cierra el día» (o «cierra el día y despliega en Producción»). Al día siguiente, conversación nueva en cualquiera de los dos agentes y «continúa»: el contexto sale del repositorio, no del chat anterior.

## Flujos típicos

**Alternar por cuota**
```text
Claude construye el lote B-04 (commit por tarea) → se agota la cuota
→ en Antigravity: «continúa» → retoma B-04 desde la primera tarea pendiente
→ al terminar abre/actualiza el PR → más tarde en Claude: «audita el PR #N»
```

**En paralelo**
```text
«planifica» → lotes B-05 (UI) y B-06 (lógica), sin archivos compartidos
→ B-05 en Antigravity y B-06 en Claude, cada uno en su rama
→ cada agente audita el PR del otro → la persona usuaria hace merge
```

## Conciliación semanal

El [agente de conciliación semanal](../standards/v1.3.2/WEEKLY_RECONCILIATION_AGENT.md) puede ejecutarse como tarea programada de Claude, en sólo lectura y sólo para los proyectos incluidos expresamente.
