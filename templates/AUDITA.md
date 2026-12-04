# AUDITA — revisar un lote publicado

> Plantilla ARC. Se copia sin cambios a `project-methodology/prompts/AUDITA.md` de cada proyecto.
> Se activa cuando la persona usuaria dice «audita», «audita el PR #N» o «revisa audita.md».

1. Identifica el PR a revisar: el que te indicaron o, si sólo hay uno abierto con lote pendiente de auditoría, ése. Si hay varios, pregunta cuál.
2. Lee `AGENTS.md`, el PR, sus commits y las tareas del lote en `TODO.md`. Revisa **el diff real**, no el resumen del constructor.
3. Si construiste tú este lote en esta misma conversación, dilo: tu revisión no cuenta como auditoría independiente.
4. Ejecuta o contrasta las pruebas que el proyecto declara en `AGENTS.md` cuando tengas acceso.
5. Dicta por tarea **APROBADA**, **CORRECCIONES** (con qué corregir exactamente) o **BLOQUEADA** (con la condición que falta). Deja la revisión en el PR y actualiza el estado en `TODO.md`.
6. Si el lote es de nivel 3–4 y no eres un agente distinto del constructor, marca el PR «pendiente de auditoría cruzada»: no se hace merge hasta que lo revise el otro agente.

No implementes correcciones en la rama del constructor salvo que te lo pidan. No hagas merge ni despliegues.
