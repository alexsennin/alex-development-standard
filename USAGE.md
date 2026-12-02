# Uso de ARC Development Standard

ARC DEVELOPMENT STANDARD **v1.3.2** es la versión vigente y de adopción obligatoria para trabajo nuevo o activo.

## Entornos
ARC es independiente del entorno. Hoy se trabaja con **Claude Code** (orquestación, auditoría y construcción compleja) y **Antigravity** (construcción habitual); el reparto está en [COLLABORATION](profiles/COLLABORATION.md) y los modelos en [MODEL_PROFILE](profiles/MODEL_PROFILE.md). AXIOM sigue disponible como orquestador opcional ([AXIOM_RUNTIME](standards/v1.3.2/AXIOM_RUNTIME.md)).

En entornos de selección manual, recomendar un modelo no cambia el selector: la persona usuaria lo elige. No iniciar una sesión interactiva con un modelo de clase ROUTER esperando routing automático.

## Adopción
1. SOURCE_VERSION = `standards/v1.3.2/`.
2. Leer `CORE.md`.
3. Confirmar TARGET_REPO/TARGET_ROOT/rama/estado Git.
4. Leer `AGENTS.md` del proyecto. Si se usa Claude Code, el proyecto tiene un `CLAUDE.md` con sólo `@AGENTS.md`.
5. Adoptar v1.3.2 antes del siguiente cambio sustantivo.

## Producción
Ningún agente interpreta `publica`, `push` o `sube` como autorización de Producción. Sólo una instrucción explícita de desplegar/aplicar en Producción habilita RELEASE.
