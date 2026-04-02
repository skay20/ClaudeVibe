# AgenticRepoBuilder

Sistema multi-agente para desarrollo de software profesional con Claude Code. Convierte PRDs en código de producción con mínimos errores, QA automático, y trazabilidad completa.

---

## Inicio rápido

### 1. Configura el contexto de tu proyecto

Edita estos archivos antes del primer run:

| Archivo | Qué poner |
|---|---|
| `.ai/context/CORE.md` | Info del proyecto, convenciones generales |
| `.ai/context/STANDARDS.md` | Lenguaje, framework, convenciones de código |
| `.ai/context/SECURITY.md` | Requerimientos de seguridad y compliance |
| `.ai/context/TESTING.md` | Stack de testing, comandos, cobertura objetivo |

### 2. Escribe tu PRD

Abre `docs/PRD.md` y reemplaza el contenido placeholder con tu PRD real.

No necesita ser perfecto — el `intent_translator` lo estructurará y te hará preguntas de calibración.

### 3. Abre Claude Code y arranca

```bash
cd tu-proyecto
claude
```

Luego en Claude Code:
```
Start a new run in AgentL mode
```

El sistema hace el resto.

---

## Arquitectura del sistema

```
docs/PRD.md  ──►  god_orchestrator
                       │
                  initializer         ← valida PRD, calibra proyecto
                       │
                  intent_translator   ← estructura requirements + acceptance criteria
                       │
                  context_curator     ← empaqueta contexto relevante (standard/strict)
                       │
                  stack_advisor       ← elige stack tech (si no hay ADR)
                       │
                  architect           ← diseña ARCHITECTURE.md + ADR
                       │
                  planner             ← crea plan.md con slices implementables
                       │
              ┌── implementer ──┐     ← escribe código, tests, corre lint/tests
              │   (por slice)   │
              └─────────────────┘
                       │
                  qa_reviewer         ← re-corre todos los gates, detecta stubs
                       │
                  security_reviewer   ← escanea vulnerabilidades (strict)
                       │
                  docs_writer         ← actualiza README, ARCHITECTURE.md, etc.
                       │
                  release_manager     ← versiona, CHANGELOG, release notes
```

---

## Modos de ejecución

| Modo | Comportamiento | Usar cuando |
|---|---|---|
| **AgentX** | Completamente autónomo | Confías en el sistema, iteraciones rápidas |
| **AgentL** | Pide aprobación en gates clave | Modo default recomendado |
| **AgentM** | Aprobación + review de artefactos en cada gate | Cambios críticos, breaking changes |

---

## Tiers de flujo

| Tier | Cuándo | Descripción |
|---|---|---|
| `lean` | Fix de un archivo, docs-only | Pipeline mínimo, rápido |
| `standard` | Feature nueva, multi-archivo | Pipeline completo con arquitectura y planning |
| `strict` | Proyecto nuevo, breaking change, auth/payments | Máxima validación, incluye security review |

El orchestrator determina el tier automáticamente según las señales del PRD, o podés forzarlo:

```
Start a strict run    # fuerza tier strict
Start a lean run      # fuerza tier lean
```

---

## Estructura de un run

```
runs/
└── <project_id>/
    └── <run_id>/
        ├── artifacts/
        │   ├── intent.md          ← requirements estructurados
        │   ├── plan.md            ← slices de implementación
        │   ├── diff_summary.md    ← qué se implementó
        │   ├── qa_report.md       ← resultado de todos los gates
        │   ├── release_notes.md   ← notas de release
        │   └── decisions.md       ← log de todas las decisiones tomadas
        ├── state/
        │   └── run.json           ← estado actual del run
        └── metrics/
            ├── initializer.json
            ├── implementer.json
            └── ...
```

---

## Configuración

El archivo principal de configuración es `.agentic/settings.json`.

Los settings más importantes:

```json
{
  "run_mode": { "preferred": "AgentL" },
  "flow_control": { "default_tier": "standard" },
  "checks": {
    "lint_command": "npm run lint",
    "test_command": "npm test",
    "typecheck_command": "npx tsc --noEmit"
  }
}
```

---

## Cuando algo se bloquea

El agente bloqueado escribe en `runs/<id>/artifacts/questions.md`. Lee el archivo, responde la pregunta, y continúa:

```
Continue the run — the answer is: [tu respuesta]
```

---

## Agentes disponibles

| Agente | Rol |
|---|---|
| `god_orchestrator` | Director — coordina todo el pipeline |
| `initializer` | Valida PRD, calibra el proyecto |
| `intent_translator` | Estructurá requirements con acceptance criteria |
| `context_curator` | Empaqueta contexto relevante para el run |
| `stack_advisor` | Elige y documenta el stack tecnológico |
| `architect` | Diseña la arquitectura e ARCHITECTURE.md |
| `planner` | Crea plan.md con slices implementables |
| `implementer` | **Único agente que escribe código** |
| `design_system_governor` | Mantiene design system para proyectos UI |
| `qa_reviewer` | Corre todos los gates de calidad |
| `security_reviewer` | Escanea vulnerabilidades de seguridad |
| `docs_writer` | Actualiza la documentación |
| `release_manager` | Versiona y genera release notes |

---

## Principios del sistema

1. **Todo código traza a un requirement** — no existe código sin PRD.
2. **El implementer es el único escritor de código** — separación estricta de roles.
3. **Las métricas son la fuente de verdad** — el orchestrator lee archivos, no confía en texto.
4. **Los gates son irrevocables** — QA falla → release bloqueado, siempre.
5. **Cero stubs** — si no se puede implementar algo, el sistema bloquea y pregunta.
6. **Scope creep prohibido** — nada que no esté en el PRD se implementa.
