# COLLABORATION — varios agentes sobre los mismos repositorios

**Estado:** perfil operativo opcional (no normativo). **Revisión:** 2026-12-02.  
**Norma prevalente:** [CORE](../standards/v1.3.2/CORE.md), [GIT_WORKFLOW](../standards/v1.3.2/GIT_WORKFLOW.md), [TESTING_STANDARD](../standards/v1.3.2/TESTING_STANDARD.md).  
**Relacionados:** [MODEL_PROFILE](MODEL_PROFILE.md) · [BATCH_ROUTING](BATCH_ROUTING.md).

Acuerdo de trabajo entre **Claude Code** y **Antigravity** en los proyectos de IntegraTech. Las reglas de ARC (autorización, Producción, evidencia) son idénticas para ambos; este perfil sólo reparte roles y evita que se pisen.

## Reparto de roles

| | Claude Code | Antigravity |
| --- | --- | --- |
| Rol principal | ORQUESTADOR: lotes, tarjetas, Execution Packets; auditor de lo que construye Antigravity | CONSTRUCTOR habitual: UI, CRUD, formularios, pruebas |
| También | Construye lógica compleja, cambios entre módulos, Apps Script delicado, migraciones | Audita lo que construye Claude |

El ORQUESTADOR asigna constructor por lote en la tarjeta. La persona usuaria puede cambiar la asignación en cualquier momento.

## Reglas

1. **Quien construye no audita.** Toda auditoría la hace el otro agente. En Nivel 3–4 esto es obligatorio y cubre la «revisión EXPERT independiente en contexto separado» de TESTING_STANDARD: modelos de proveedores distintos reducen sesgos compartidos.
2. **GitHub es el canal.** Un lote = una rama `batch/<ID>` = un PR. El retorno entre agentes es «revisa el PR #N»; no se copian informes entre chats.
3. **Un escritor por rama.** Los dos agentes nunca trabajan a la vez en la misma rama ni en los mismos archivos. Para trabajo en paralelo: ramas distintas, sin archivos compartidos; si comparten contrato o esquema, se ordenan los lotes.
4. **Reclamar antes de editar.** El constructor marca la tarea en `TODO.md` como «en curso — Claude» o «en curso — Antigravity» y lo publica en el primer commit de la rama. Una tarea ya reclamada no se toma sin que la persona usuaria lo indique.
5. **Correcciones vuelven al constructor.** El auditor describe la corrección en el PR; no la implementa en la rama ajena salvo que la persona usuaria lo pida.
6. **Merge y Producción son de la persona usuaria.** Ningún agente hace merge a la rama principal ni despliega sin instrucción explícita («haz merge del PR #N», «despliega en Producción»). Push y PR no autorizan nada más.
7. **Una sola fuente de instrucciones.** `AGENTS.md` en la raíz del proyecto. `CLAUDE.md` contiene sólo `@AGENTS.md`. Antigravity lee `AGENTS.md`; si su configuración exige otro archivo de reglas, también sólo lo referencia.
8. **Estado en el repositorio, no en el chat.** Ningún agente asume que el otro conoce una conversación; lo necesario queda en `project-methodology/`, en el PR o en el commit.

## Flujo típico

```text
Usuario: intención
  → Claude (ORQUESTADOR): lotes + tarjetas + prompts neutrales
  → Usuario: autoriza lote(s) y elige dónde ejecutar
  → Constructor: rama batch/<ID>, reclama en TODO, implementa, CHECK, push, PR
  → Auditor (el otro agente): revisa el PR, dicta estado por tarea
  → Correcciones al constructor  |  Usuario: merge  |  RELEASE sólo con orden explícita
```

## Conciliación semanal

El [agente de conciliación semanal](../standards/v1.3.2/WEEKLY_RECONCILIATION_AGENT.md) puede ejecutarse como tarea programada de Claude, en sólo lectura y sólo para los proyectos incluidos expresamente.
