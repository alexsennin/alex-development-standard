# CIERRA — cierre del día

> Plantilla ARC. Se copia sin cambios a `project-methodology/prompts/CIERRA.md` de cada proyecto.
> Se activa cuando la persona usuaria dice «cierra el día», «cierre del día» o «revisa cierra.md».

Objetivo: dejar el día cerrado en un solo proceso (auditar, integrar en `main` y dejar el estado listo) para que mañana baste con abrir una conversación nueva y escribir «continúa».

**La orden «cierra el día» autoriza** auditar los PR abiertos del día y hacer merge a `main` de los que resulten aprobados según las reglas de abajo. **No autoriza desplegar.** Si la misma orden incluye «y despliega en Producción», el despliegue se hace al final con el procedimiento del proyecto.

**Proyectos donde el merge a `main` despliega** (por ejemplo, Vercel publica `main` automáticamente; `AGENTS.md` lo declara): el merge cuenta como despliegue. Sin «… y despliega en Producción», el cierre audita y deja los PR aprobados **listos para merge**, sin integrarlos.

Pregunta sólo lo indispensable: lo que no puedas resolver con estas reglas. No pidas confirmación para lo que ya está autorizado.

## 1. Recoger el día
1. Confirma repositorio, rama y estado Git; haz `git fetch`.
2. Si hay cambios locales sin commit de una tarea, haz commit y push a su rama de trabajo. Si la tarea está a medias, márcala así en `TODO.md` y en el PR; no la presentes como terminada.
3. Lista los PR abiertos contra `main` y su estado.

## 2. Auditar
Aplica [AUDITA](AUDITA.md) a cada PR abierto. Ejecuta las comprobaciones locales de `AGENTS.md` sobre la rama del PR.

## 3. Decidir qué entra a `main`

| Situación del PR | Qué hacer |
| --- | --- |
| APROBADO, nivel 1–2, comprobaciones en verde | **Merge** sin preguntar |
| APROBADO, nivel 3–4, auditado por el agente que **no** lo construyó | **Merge** sin preguntar |
| Nivel 3–4 construido por el mismo agente que audita ahora | No merge: queda «pendiente de auditoría cruzada» para el otro agente |
| CORRECCIONES o BLOQUEADO | No merge: queda abierto con la corrección descrita en el PR |
| Tarea a medias | No merge: queda abierto; se retoma con «continúa» |
| Conflicto con `main` que no sea trivial | No merge: describe el conflicto y pregunta |

Haz merge sin reescribir historial (sin squash ni force push, salvo que el proyecto declare otra política). Integra los PR de uno en uno y repite las comprobaciones si un merge cambia la base de los siguientes.

## 4. Verificar `main`
Después de los merges, cámbiate a `main` actualizado y ejecuta las comprobaciones locales de `AGENTS.md`. Si fallan, detente: informa qué merge lo provocó y propone la reversión; no reviertas sin confirmación.

## 5. Dejar el estado para mañana
1. En una rama `cierre/AAAA-MM-DD`, actualiza `project-methodology/PROJECT_STATE.md` como fotografía del presente: fecha, qué se integró hoy, qué quedó abierto y por qué, y **un siguiente paso concreto**. Actualiza los estados de `TODO.md`.
2. Commit, push, PR y merge de esa rama (forma parte de la orden de cierre). Nunca hagas push directo a `main`.

## 6. Despliegue (sólo si la orden lo incluyó)
Si la persona usuaria dijo «… y despliega en Producción», despliega `main` verificado con el procedimiento de `AGENTS.md` y del proyecto, y comprueba el recorrido afectado. Si algo integrado hoy toca datos, esquema, permisos o pagos, aplica la ruta ampliada de RELEASE antes de desplegar.

## 7. Informe final (breve)

```text
CIERRE DEL DÍA — [proyecto] — [fecha]
Integrado en main: [PR y tareas]
Queda abierto: [PR — motivo — quién lo retoma]
Comprobaciones en main: [resultado]
Producción: [no desplegado / desplegado versión X y verificado]
Siguiente paso: [el mismo que quedó en PROJECT_STATE]
Puedes cerrar esta conversación. Mañana abre una nueva y escribe «continúa».
```
