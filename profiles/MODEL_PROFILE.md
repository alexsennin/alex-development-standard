# MODEL PROFILE — ARC (perfil operativo multiplataforma)

**Tipo:** perfil operativo no normativo, revisable sin cambiar la versión metodológica de ARC.  
**Revisión:** 2026-12-02.  
**Fuentes normativas:** `standards/v1.3.2/CORE.md`, `ORCHESTRATION_STANDARD.md` y `TASK_MANAGEMENT.md`.  
**Relacionados:** [BATCH_ROUTING.md](BATCH_ROUTING.md) (lotes y prompts) · [COLLABORATION.md](COLLABORATION.md) (Claude Code + Antigravity).

## Roles y quién los ocupa

ARC nombra **roles**, no modelos. Este perfil asigna quién ocupa cada rol hoy; cambiar la asignación no cambia la norma.

| Rol | Responsabilidad | Ocupante actual |
| --- | --- | --- |
| **ORQUESTADOR** | Clasificar backlog, armar lotes, recomendar modelo y nivel por lote, producir Execution Packets | Claude Code (Opus 5.5) |
| **CONSTRUCTOR** | Ejecutar lotes autorizados | Antigravity (habitual) o Claude Code, según lote |
| **AUDITOR** | Revisar el lote publicado en GitHub y dictar estado por tarea | El agente que **no** construyó ese lote (ver COLLABORATION) |

Hasta 2026-12-02 el rol ORQUESTADOR lo ocupaba GPT-6.1 Sol («SOL» en versiones anteriores de estos perfiles). Los modelos GPT quedan fuera de operación; si se reincorporan, se añaden aquí sin tocar la norma.

## Regla central: recomendar, no sólo ofrecer opciones

Para **cada lote**, antes del prompt copiable, el ORQUESTADOR emite **un modelo concreto + nivel de razonamiento**, **una alternativa con su nivel** y el motivo en 1–2 frases. El análisis técnico lo hace el orquestador; la persona usuaria sólo decide si acepta y dónde ejecuta según su cuota real. Una tabla sin elección o «elige el modelo disponible» no cumple.

Los nombres de modelos, proveedores, plataformas y niveles **nunca** entran al prompt copiable de ejecución ni al de retorno: van en la tarjeta para el usuario.

```text
LOTE: [id real] — [resultado concreto]
MODELO RECOMENDADO: [nombre exacto] — [nivel real del selector]
ALTERNATIVA: [nombre exacto] — [nivel]
POR QUÉ ÉSTE: [probabilidad de completar bien, razonamiento necesario, cuota por lote aprobado]
CUÁNDO USAR LA ALTERNATIVA: [cuota agotada, disponibilidad o cambio de complejidad]
AUDITORÍA: [modelo + nivel del otro agente] — [alternativa]
CONFIANZA: [alta / media / baja]
```

- Sugerir el **menor nivel suficiente**; si el nivel no está confirmado en el selector, decirlo en la tarjeta, sin inventarlo.
- Si un lote mezcla dificultades incompatibles, **separarlo** en vez de pagar un modelo caro para todo.
- Medir eficiencia por **tareas aprobadas por cuota consumida** (incluye reintentos y defectos), no por tokens por intento. No inventar cuotas, precios ni porcentajes.

## Catálogo activo

| Modelo | Entorno | Capacidad ARC típica | Función preferida | Niveles |
| --- | --- | --- | --- | --- |
| **Claude Opus 5.5** | Claude Code | EXPERT | Orquestación, arquitectura, contratos, auditoría de alto riesgo, depuración con causa incierta | high / xhigh |
| **Claude Sonnet 5.5** | Claude Code | ADVANCED | Construcción entre módulos, refactor focal, pruebas, Apps Script con lógica no trivial | medium / high |
| **Claude Haiku 5.5** | Claude Code | ROUTER / FOCUSED | Clasificación, documentación, cambios mecánicos aislados | low / medium |
| **Claude Fable 5.1** | Claude Code | FRONTIER (hipótesis) | Desbloqueo excepcional tras EXPERT con evidencia nueva | según selector |
| **Gemini 3.8 Flash** | Antigravity | FOCUSED / ADVANCED | Constructor habitual: UI, CRUD, formularios, pruebas, ciclos largos | High |
| **Gemini 4 Hydrogen** | Antigravity | ADVANCED | Integraciones y depuración con varias piezas ya delimitadas | High |
| **Gemini 4 Argon** | Antigravity | EXPERT / FRONTIER condicionado | Auditoría independiente de lo que construye Claude; arquitectura exigente | High, según selector |

Las asignaciones son **hipótesis operativas a medir**, no clasificaciones definitivas. Comprobar disponibilidad y cuota real en cada producto. En Claude Code, el nivel corresponde al esfuerzo de razonamiento (`low`–`max`) del selector.

## Matriz de trabajo

| Trabajo | Recomendación principal | Alternativa |
| --- | --- | --- |
| Arquitectura, contratos de datos, clasificación EXPERT, Execution Packets | Claude Opus 5.5 high | Gemini 4 Argon High |
| Auditoría de lógica financiera, seguridad, migraciones o datos | Modelo del **otro proveedor** respecto al constructor: Opus 5.5 high si construyó Antigravity; Argon High si construyó Claude | El otro EXPERT disponible, en contexto separado |
| UI, formularios, CRUD, validaciones y pruebas corrientes | Gemini 3.8 Flash High | Claude Sonnet 5.5 medium |
| Construcción entre módulos o depuración ya delimitada | Claude Sonnet 5.5 high | Gemini 4 Hydrogen High |
| Documentación, triage, extracción, ajustes mecánicos | Claude Haiku 5.5 low | Gemini 3.8 Flash |
| Problema no resuelto tras EXPERT con evidencia nueva | Claude Fable 5.1 o Opus 5.5 xhigh | Gemini 4 Argon High |

Una actividad de riesgo elevado conserva los controles de ARC aunque la implementación use un ejecutor económico. Una tarea puede tener *análisis EXPERT*, *ejecución FOCUSED/ADVANCED* y *auditoría EXPERT* con modelos distintos.

## Perfil de capacidades (abstracto)

| Capacidad | Enrutamiento sugerido |
| --- | --- |
| ROUTER | Claude Haiku 5.5 low; Gemini 3.8 Flash — sólo aislado y sin escritura |
| FOCUSED | Gemini 3.8 Flash; Claude Haiku 5.5 o Sonnet 5.5 |
| ADVANCED | Claude Sonnet 5.5 high; Gemini 4 Hydrogen High |
| EXPERT | Claude Opus 5.5 high; Gemini 4 Argon High |
| FRONTIER | Claude Fable 5.1 / Opus 5.5 xhigh; Gemini 4 Argon — excepcional |

## Límites

- Primero problema, dependencias y aceptación; después la recomendación. **No entregar lotes sin recomendación concreta.**
- Dos intentos sin evidencia nueva → detener y elevar; no gastar cuota repitiendo el enfoque.
- Si el modelo preferido está agotado, decide la persona usuaria; no se interroga al ejecutor sobre plataforma o modelo.
- Ninguna recomendación cambia el selector ni autoriza liberar, migrar o editar datos productivos.
- AXIOM es opcional y no requisito de ARC.
