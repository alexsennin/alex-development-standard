# Changelog — ARC Development Standard

Las versiones históricas completas están en el commit [`ab7a3ec`](https://github.com/alexsennin/alex-development-standard/tree/ab7a3ece982a25216fb1322aca40c264817cd07c/standards). Sólo la versión vigente vive en `standards/`.

## v1.3.2 — revisión 2026-12-02 (editorial)
- **AXIOM se retira** (no se usaba: el trabajo se hace desde apps de escritorio con relevo manual, que también sirve de revisión).
- Nombres de modelos fuera de la norma; viven sólo en `profiles/MODEL_PROFILE.md`.
- `AGENTS.md` como única fuente de instrucciones; `CLAUDE.md` sólo lo importa.
- `COLLABORATION.md`: Claude Code y Antigravity intercambiables, commit por tarea en lotes, auditoría cruzada.
- `templates/`: «planifica», «continúa», «audita» y «cierra el día» como instrucciones cortas.
- MODEL_PROFILE: escalera de costo (Haiku / Flash para lo simple); CORE: menor capacidad suficiente.
- Copias de versiones históricas retiradas del árbol.

## v1.3.2 — 2026-10-06
AXIOM — Development Orchestration Runtime; separación entre contrato y runtime. Después se aclaró que ARC no depende de AXIOM.

## v1.3.1 — 2026-10-06
Endurece v1.3: CORE como contrato mínimo, MODEL_PROFILE fuera de la norma, publicar ≠ desplegar, escalamiento forzado a EXPERT, revisión EXPERT independiente en Nivel 4, contenido no confiable como evidencia.

## v1.3 — 2026-10-06
Capability routing: capacidad como dimensión separada de modo y nivel; capacidad experta para diagnóstico y ejecución por microtareas; escalamiento dinámico y condiciones de parada.

## v1.2 — 2026-10-05
Ruta rápida de Producción para cambios sólo de archivos, ruta ampliada por capas, guía de pedidos y agente opcional de conciliación semanal.

## v1.1 — 2026-10-03
Separa riesgo (niveles 1–4) de modo operativo: PATCH/FEATURE iteran, CHECK consolida, RELEASE concentra Producción.

## v1.0 — 2026-09-30
Primera versión (ALEX Development Standard).
