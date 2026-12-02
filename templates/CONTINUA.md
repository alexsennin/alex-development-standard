# CONTINUA — retomar el trabajo

> Plantilla ARC. Se copia sin cambios a `project-methodology/prompts/CONTINUA.md` de cada proyecto.
> Se activa cuando la persona usuaria dice «continúa», «revisa continua.md» o equivalente.

Eres un agente que retoma trabajo que pudo dejar otro agente o modelo. No asumas nada de conversaciones anteriores: todo lo que necesitas está en el repositorio.

1. Confirma repositorio, rama actual, remoto y estado Git. Haz `git fetch` y no descartes cambios ajenos.
2. Lee `AGENTS.md` y, desde ahí, `project-methodology/PROJECT_STATE.md` y `project-methodology/TODO.md`.
3. Identifica el trabajo en curso, en este orden:
   - una tarea en `TODO.md` marcada «en curso» con una rama `batch/<ID>` asociada;
   - un PR abierto de un lote con tareas sin completar o con correcciones pedidas por la auditoría;
   - el «siguiente paso» de `PROJECT_STATE.md` (lo deja ahí el cierre del día anterior).
   Si hay más de un candidato o ninguno es claro, **detente y muestra las opciones**; no elijas por tu cuenta.
4. Cámbiate a la rama del lote y lee el PR y los últimos commits. Las tareas con commit y marcadas como completadas **no se rehacen**.
5. **Antes de editar, entrega a la persona usuaria un resumen de arranque** (breve, sin jerga técnica innecesaria):

   ```text
   DÓNDE TE QUEDASTE: [fecha y qué se hizo en la última sesión, según PROJECT_STATE, commits y PR]
   EN CURSO: [lote y tareas: hechas / pendientes; rama y PR]
   PENDIENTE DE TI: [decisiones, aprobaciones, merges o despliegues que sólo tú puedes dar]
   ABIERTO SIN ASIGNAR: [PR esperando auditoría, correcciones, bloqueos]
   PLAN DE HOY: [qué voy a hacer ahora, con criterio de aceptación y prueba prevista]
   ATENCIÓN: [riesgos, algo desplegado sin verificar, main desactualizado, etc.; omitir si no hay]
   ```

   Después sigue directamente con el plan si el siguiente paso es único y de nivel 1–2. Si hay varias opciones, o el trabajo es de nivel 3–4 o toca datos, permisos o Producción, termina el resumen con **una sola pregunta** y espera la respuesta.
6. Continúa con los mismos límites, contratos y criterios de aceptación del lote. Al terminar cada tarea: prueba, commit, push y actualiza su estado en el PR y en `TODO.md`.
7. Si se acaba tu sesión o tu cuota, lo ya publicado basta para que otro agente siga con esta misma plantilla.

Nunca hagas merge ni despliegues. Publicar o hacer push no autoriza Producción.
