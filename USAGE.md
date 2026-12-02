# Uso de ARC Development Standard

ARC DEVELOPMENT STANDARD **v1.3.2** es la versión vigente y de adopción obligatoria para trabajo nuevo o activo.

## Entornos
ARC es independiente del entorno. Hoy se trabaja con **Claude Code** y **Antigravity**, intercambiables: [COLLABORATION](profiles/COLLABORATION.md). Modelos y escalera de costo: [MODEL_PROFILE](profiles/MODEL_PROFILE.md).

## Instrucciones cortas
En cada proyecto adoptado basta escribir «planifica», «continúa», «audita» o «cierra el día» ([plantillas](templates/)). Una conversación por día: se cierra con «cierra el día» y se empieza con «continúa».

En entornos de selección manual, recomendar un modelo no cambia el selector: la persona usuaria lo elige. No iniciar una sesión interactiva con un modelo de clase ROUTER esperando routing automático.

## Adopción
1. SOURCE_VERSION = `standards/v1.3.2/`.
2. Leer `CORE.md`.
3. Confirmar TARGET_REPO/TARGET_ROOT/rama/estado Git.
4. Leer `AGENTS.md` del proyecto. Si se usa Claude Code, el proyecto tiene un `CLAUDE.md` con sólo `@AGENTS.md`.
5. Copiar `templates/` a `project-methodology/prompts/` y enlazarlas desde `AGENTS.md`.
6. Adoptar v1.3.2 antes del siguiente cambio sustantivo.

## Producción
Ningún agente interpreta `publica`, `push` o `sube` como autorización de Producción. Sólo una instrucción explícita de desplegar/aplicar en Producción habilita RELEASE.
