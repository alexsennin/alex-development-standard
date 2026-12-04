# MODEL PROFILE — ARC (perfil operativo multiplataforma)

**Tipo:** perfil operativo no normativo, revisable sin cambiar la versión metodológica de ARC.  
**Revisión:** 2026-12-02.  
**Fuentes normativas:** `standards/v1.3.2/CORE.md`, `ORCHESTRATION_STANDARD.md` y `TASK_MANAGEMENT.md`.  
**Relacionados:** [BATCH_ROUTING](BATCH_ROUTING.md) · [COLLABORATION](COLLABORATION.md) · [plantillas](../templates/).

## Objetivo: maximizar trabajo aprobado por suscripción

Cada modelo superior consume más cuota. **El trabajo simple va al modelo más económico que lo complete bien a la primera.** Usar un modelo caro para un ajuste simple no mejora el resultado; sólo agota antes la suscripción. El modelo superior se justifica por incertidumbre, riesgo o un fallo previo, nunca por costumbre.

## Escalera de costo

Empezar en el escalón más bajo que pueda completar la tarea sin reintentos previsibles. Subir **un escalón** cuando hay evidencia: el modelo falló dos veces, apareció incertidumbre de causa o arquitectura, o CORE exige EXPERT por una señal de riesgo.

| Escalón | Capacidad ARC | Claude Code | Antigravity | Trabajo típico |
| --- | --- | --- | --- | --- |
| 1 | FOCUSED | **Haiku 5.5** (low / medium) | **Gemini 3.8 Flash** | Ajustes de código simples, textos, estilos, un bug con causa clara, documentación, cambios mecánicos, pruebas sencillas |
| 2 | ADVANCED | **Sonnet 5.5** (medium / high) | **Gemini 4 Hydrogen** · Gemini Neon (por medir) | Funciones nuevas, CRUD con reglas, cambios en varios archivos, depuración con hipótesis clara, planificar lotes |
| 3 | EXPERT | **Opus 5.5** (high) | **Gemini 4 Argon** | Causa desconocida, arquitectura, auth/permisos, datos persistentes, migraciones, pagos, auditoría de nivel 3–4 |
| 4 | FRONTIER | Fable 5.1 o Opus 5.5 xhigh (por medir) | Gemini 4 Argon (máximo nivel) | Excepcional: problema no resuelto tras EXPERT con evidencia nueva |

Reglas de uso:
- **PATCH / Nivel 1 con causa clara → escalón 1.** Haiku o Flash. Es el caso por defecto para «ajusta esto».
- **Planificar** una lista de actividades suele ser escalón 2. Opus sólo si hay que decidir arquitectura o riesgos de datos.
- **Separar análisis de ejecución:** un EXPERT diagnostica y deja un Execution Packet; la implementación vuelve al escalón 1–2.
- **Bajar el nivel de razonamiento antes que el modelo:** dentro de un escalón, usar el menor nivel que alcance.
- **Subagentes en Claude Code:** una sesión en Opus o Sonnet puede delegar microtareas mecánicas a un subagente Haiku dentro del alcance autorizado. El trabajo delegado se cobra a la tarifa de Haiku.
- **Equivalencia entre entornos:** cada escalón tiene opción en los dos entornos para poder cambiar de uno a otro cuando se agote la cuota, sin cambiar la tarea ni el prompt.

Las asignaciones son **hipótesis operativas a medir**. Comprobar disponibilidad y niveles reales en cada selector. Gemini Neon y Fable 5.1 quedan «por medir» hasta tener lotes aprobados con ellos.

## Recomendación por lote (tarjeta para la persona usuaria)

Quien planifica recomienda **un modelo + nivel concretos** y **una alternativa en el otro entorno**. Una tabla sin elección o «elige tú» no cumple. Los nombres de modelos nunca entran al prompt copiable.

```text
LOTE: [id] — [resultado concreto]
ESCALÓN: [1–4] — [capacidad]
MODELO RECOMENDADO: [nombre exacto] — [nivel]
ALTERNATIVA (otro entorno): [nombre exacto] — [nivel]
POR QUÉ: [1–2 frases: por qué este escalón basta o por qué hace falta subir]
AUDITORÍA: [agente y modelo] — sólo si el nivel lo exige
```

Si un lote mezcla tareas de escalones distintos, **se divide**: las simples no deben pagar el modelo de las difíciles.

## Medición

Medir por lote: tareas **aprobadas**, reintentos, defectos posteriores y cuota observable. Si un escalón falla repetidamente en un tipo de tarea, ajustar esta tabla. Si un escalón inferior aprueba de forma constante, bajar la recomendación. No inventar cuotas, precios ni porcentajes.

## Historial

Hasta 2026-12-02 el orquestador fue GPT-6.1 Sol («SOL») y el catálogo incluía GPT-6 Luna, GPT-6.1 Terra y GPT-6 Astra. Esos modelos quedan fuera de operación; si se reincorporan, se añaden a la escalera sin tocar la norma.

## Límites

- Primero problema, dependencias y aceptación; después la recomendación.
- Dos intentos sin evidencia nueva → detener y subir un escalón o replantear; no gastar cuota repitiendo el enfoque.
- Ninguna recomendación cambia el selector ni autoriza liberar, migrar o editar datos productivos.
