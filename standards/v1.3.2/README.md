# ARC DEVELOPMENT STANDARD v1.3.2

Versión 1.3.2, 2026-10-06. Estado: **vigente y de adopción obligatoria para todo trabajo nuevo o activo bajo ARC Development Standard**.

ARC es independiente de su herramienta de ejecución. El runtime AXIOM, introducido en esta versión, se retiró en la revisión 2026-12-02. v1.3.1 queda histórica.

## Entrada
1. Leer [CORE.md](CORE.md).
2. Leer `AGENTS.md` del proyecto y aplicar el perfil de modelos según el entorno disponible.
3. Cargar sólo documentos especializados indicados por CORE.
4. Para colaborar entre agentes, ver [COLLABORATION](../../profiles/COLLABORATION.md) y las plantillas de [templates/](../../templates/).

## Entornos compatibles
- **Claude Code** y **Antigravity:** aplicaciones de agentes; mismas reglas, tareas, autorizaciones y comprobaciones.
- Cualquier otro agente capaz de respetar el contrato.

Ningún entorno es requisito para adoptar ARC. No suponer que cambiar una recomendación de modelo modifica el selector de la aplicación.

Perfil operativo vigente: [MODEL_PROFILE](../../profiles/MODEL_PROFILE.md).

Los proyectos nuevos adoptan v1.3.2 desde el inicio. Los proyectos activos bajo ARC Development Standard deben adoptarla antes de su siguiente cambio sustantivo.