# AgenticRepoBuilder — Claude Code Project Rules

Este proyecto usa un sistema multi-agente orquestado para convertir PRDs en código de producción con mínimos errores.

---

## Cómo iniciar un run

1. Escribe o pega tu PRD en `docs/PRD.md`
2. Di: **"Start a new run"** o **"Run the orchestrator"**
3. El `god_orchestrator` toma control desde ahí

El modo por defecto es **AgentL** (pide aprobación en gates importantes).

---

## Modos de ejecución

| Modo | Cuándo usarlo |
|---|---|
| **AgentX** | Runs autónomos — confiás en el sistema |
| **AgentL** | Default — aprobás en gates clave (plan, release) |
| **AgentM** | Cambios críticos — aprobás con review de artefactos |

Para cambiar el modo: `"Start a new run in AgentX mode"`

---

## Tiers de flujo

| Tier | Cuándo | Agentes requeridos |
|---|---|---|
| `lean` | Fix de un archivo, docs-only | initializer → intent_translator → implementer → qa_reviewer → docs_writer |
| `standard` | Feature nueva, múltiples archivos | lean + architect + planner + release_manager |
| `strict` | Breaking change, proyecto nuevo, seguridad | standard + context_curator + stack_advisor + security_reviewer |

---

## Estructura del repo

```
.claude/agents/          ← definición de todos los agentes
.agentic/
  settings.json          ← configuración del pipeline
  CONSTITUTION.md        ← principios del sistema
.ai/context/             ← contexto compartido para los agentes
  CORE.md                ← políticas fundacionales del proyecto
  STANDARDS.md           ← estándares de código
  SECURITY.md            ← requerimientos de seguridad
  TESTING.md             ← estrategia de testing
  PROJECT.md             ← overlay específico del proyecto (gestionado por agentes)
docs/
  PRD.md                 ← TU INPUT — escribe aquí tu PRD
  ARCHITECTURE.md        ← generado por el architect agent
  ADR/                   ← Architecture Decision Records
runs/
  <project_id>/
    <run_id>/
      artifacts/         ← plan.md, diff_summary.md, qa_report.md, etc.
      state/             ← run.json (estado del run)
      metrics/           ← <agent_id>.json por cada agente
```

---

## Reglas globales para todos los agentes

1. **Nunca escribir código sin un plan aprobado.** El implementer es el único agente que escribe código de aplicación.
2. **Nunca asumir que un archivo existe.** Siempre leer antes de referenciar.
3. **Nunca marcar status=ok sin verificar el Definition of Done.**
4. **Nunca modificar contenido fuera de bloques gestionados** (`BEGIN_MANAGED`/`END_MANAGED`).
5. **Siempre escribir métricas** — incluso si el agente falla.

---

## Comandos útiles

```
"Start a new run"                          → inicia pipeline completo en AgentL
"Start a new run in AgentX mode"           → pipeline autónomo
"Start a lean run"                         → tier lean (fix rápido)
"Start a strict run"                       → tier strict (máxima validación)
"Show me the plan for the current run"     → muestra plan.md del run activo
"What's the status of the current run?"   → muestra run.json
"Resume run <run_id> from phase 8"         → reanuda desde una fase específica
```

---

## Cuando algo se bloquea

El agente bloqueado escribe en:
```
runs/<project_id>/<run_id>/artifacts/questions.md
```

Lee ese archivo para saber qué información falta, responde la pregunta, y di:
```
"Continue the run — the answer is: [tu respuesta]"
```

---

## Primer run en un proyecto nuevo

Para un proyecto nuevo desde cero:
1. Edita `.ai/context/STANDARDS.md` con tus convenciones de código
2. Edita `.ai/context/SECURITY.md` con tus requerimientos de seguridad
3. Edita `.ai/context/TESTING.md` con tu estrategia de testing
4. Escribe el PRD en `docs/PRD.md`
5. Di: `"Start a new run in AgentL mode"`

El sistema te hará preguntas de calibración en una sola ráfaga, luego arranca.
