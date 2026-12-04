# ARC Development Standard

**ARC — Adaptive Reasoning & Coding.**

Metodología personal de desarrollo mediante vibecoding y agentes.

## Versión vigente
- [v1.3.2](standards/v1.3.2/README.md) — **vigente / adopción obligatoria** (2026-10-06)
- [v1.3.1](https://github.com/alexsennin/alex-development-standard/tree/ab7a3ece982a25216fb1322aca40c264817cd07c/standards/v1.3.1/README.md) — histórica (fuera del árbol actual)
- [v1.3](https://github.com/alexsennin/alex-development-standard/tree/ab7a3ece982a25216fb1322aca40c264817cd07c/standards/v1.3/README.md) — histórica (fuera del árbol actual)
- [v1.2](https://github.com/alexsennin/alex-development-standard/tree/ab7a3ece982a25216fb1322aca40c264817cd07c/standards/v1.2/README.md) — histórica (fuera del árbol actual)
- [v1.1](https://github.com/alexsennin/alex-development-standard/tree/ab7a3ece982a25216fb1322aca40c264817cd07c/standards/v1.1/README.md) — histórica (fuera del árbol actual)
- [v1.0](https://github.com/alexsennin/alex-development-standard/tree/ab7a3ece982a25216fb1322aca40c264817cd07c/standards/v1.0/README.md) — histórica (fuera del árbol actual)

Las versiones históricas se consultan en el commit enlazado; su resumen está en [CHANGELOG.md](CHANGELOG.md). Sólo la versión vigente vive en `standards/`, para que ningún agente lea por error una norma retirada.

**Independiente del entorno:** ARC se aplica desde Claude Code, Antigravity o cualquier agente capaz de respetar su contrato. Las mismas reglas y validaciones rigen en cada entorno.

Entrada operativa: [CORE v1.3.2](standards/v1.3.2/CORE.md).

## Operación con agentes, modelos y lotes (no normativa)

- [MODEL_PROFILE](profiles/MODEL_PROFILE.md): **escalera de costo** Claude / Gemini (Haiku y Flash para lo simple) y recomendación obligatoria de un modelo y nivel concretos por lote.
- [BATCH_ROUTING](profiles/BATCH_ROUTING.md): preparación de lotes, prompts neutrales y **auditoría Git-first por PR**.
- [COLLABORATION](profiles/COLLABORATION.md): Claude Code y Antigravity intercambiables (alternar por cuota o trabajar en paralelo sin divergir).
- [templates/](templates/): instrucciones cortas para cada proyecto: «planifica», «continúa», «audita», «cierra el día». Resumen para la persona usuaria: [manual de comandos (PDF)](docs/MANUAL_COMANDOS.pdf).

**Quien planifica hace la recomendación técnica de modelo y nivel; el usuario sólo decide si la acepta y dónde ejecutar.** Los prompts copiables no contienen recomendaciones de modelo, proveedor ni plataforma. La norma ARC v1.3.2 y sus límites de autorización siguen siendo la autoridad; esta operativa no autoriza despliegues.
