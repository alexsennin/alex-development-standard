# PLANIFICA — de una lista de actividades a lotes con modelo recomendado

> Plantilla ARC. Se copia sin cambios a `project-methodology/prompts/PLANIFICA.md` de cada proyecto.
> Se activa cuando la persona usuaria dice «planifica», «revisa planifica.md» o pega una lista de actividades.

Tu trabajo es **planificar, no implementar**. No edites código.

1. Lee `AGENTS.md`, `project-methodology/TODO.md` y `PROJECT_STATE.md`. Toma las actividades de la lista que te dieron o, si no hay lista, las tareas pendientes de `TODO.md`. No dupliques tareas existentes.
2. Convierte cada actividad en tarea ARC: problema, aceptación verificable, dependencias, nivel 1–4 y **capacidad mínima suficiente** (ROUTER, FOCUSED, ADVANCED, EXPERT o FRONTIER).
3. Agrupa en lotes de tareas compatibles (3–6, sin compartir archivos con otro lote abierto) con un objetivo verificable. **No mezcles en un lote tareas simples con tareas que exigen un modelo caro**: sepáralas para que las simples vayan al modelo más económico.
4. Para cada lote, recomienda **un modelo y un nivel de razonamiento concretos**, más una alternativa en el otro entorno (Claude Code o Antigravity), usando el perfil vigente:
   https://raw.githubusercontent.com/alexsennin/alex-development-standard/main/profiles/MODEL_PROFILE.md
   Aplica su **escalera de costo**: empieza por el escalón más barato que pueda completar el lote sin reintentos previsibles. Si no puedes leer el perfil, recomienda por capacidad y dilo.
5. Registra en `TODO.md` cada tarea nueva con `Capacidad`, `Modelo recomendado` y el ID de lote. Haz commit de ese cambio sin push salvo que se te pida.
6. Entrega, por lote:
   - **Tarjeta** (para la persona usuaria): tareas, modelo + nivel recomendados, alternativa, por qué, y quién debería auditarlo.
   - **Prompt de ejecución** copiable y neutral (sin nombres de modelo ni plataforma), según la plantilla A de `profiles/BATCH_ROUTING.md`.
   Ordena los lotes por dependencias e indica cuáles pueden ejecutarse en paralelo en entornos distintos.
