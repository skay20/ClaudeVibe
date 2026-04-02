# REPO_MANIFEST — AgenticRepoBuilder
<!-- Last-Generated: 2026-04-02T00:00:00Z by=repo_maintainer run=initial -->

Declara cada archivo del repo con su tipo de ownership y agente responsable.

## Ownership types

| Tipo | Definición |
|---|---|
| **Managed** | El agente crea y reescribe el archivo completo. Nunca modificar manualmente. |
| **Hybrid** | El agente escribe solo dentro de bloques `BEGIN_MANAGED`/`END_MANAGED`. El humano puede editar el resto. |
| **Human** | Solo el humano modifica. Ningún agente toca este archivo. |

---

<!-- BEGIN_MANAGED by=repo_maintainer -->
## Inventario de archivos

| file | ownership | managed_by | template_origin | last_generated |
|---|---|---|---|---|
| **Framework — Config** | | | | |
| `.agentic/CONSTITUTION.md` | Human | — | — | — |
| `.agentic/settings.json` | Human | — | — | — |
| `.agentic/CHANGELOG.md` | Hybrid | repo_maintainer | — | 2026-04-02 |
| `CLAUDE.md` | Human | — | — | — |
| `.gitignore` | Human | — | — | — |
| `CODEOWNERS` | Human | — | — | — |
| `.env.example` | Hybrid | template_librarian | governance_pack | 2026-04-02 |
| **Framework — Agents** | | | | |
| `.claude/agents/_CORE.md` | Human | — | — | — |
| `.claude/agents/god_orchestrator.md` | Human | — | — | — |
| `.claude/agents/initializer.md` | Human | — | — | — |
| `.claude/agents/intent_translator.md` | Human | — | — | — |
| `.claude/agents/context_curator.md` | Human | — | — | — |
| `.claude/agents/stack_advisor.md` | Human | — | — | — |
| `.claude/agents/architect.md` | Human | — | — | — |
| `.claude/agents/planner.md` | Human | — | — | — |
| `.claude/agents/implementer.md` | Human | — | — | — |
| `.claude/agents/qa_reviewer.md` | Human | — | — | — |
| `.claude/agents/security_reviewer.md` | Human | — | — | — |
| `.claude/agents/docs_writer.md` | Human | — | — | — |
| `.claude/agents/release_manager.md` | Human | — | — | — |
| `.claude/agents/design_system_governor.md` | Human | — | — | — |
| `.claude/agents/repo_maintainer.md` | Human | — | — | — |
| `.claude/agents/template_librarian.md` | Human | — | — | — |
| `.claude/agents/migration_manager.md` | Human | — | — | — |
| **Context** | | | | |
| `.ai/context/CORE.md` | Human | — | — | — |
| `.ai/context/STANDARDS.md` | Human | — | — | — |
| `.ai/context/TESTING.md` | Human | — | — | — |
| `.ai/context/SECURITY.md` | Human | — | — | — |
| `.ai/context/PROJECT.md` | Hybrid | context_curator | — | — |
| **Docs — Generated** | | | | |
| `docs/PRD.md` | Hybrid | intent_translator | — | — |
| `docs/ARCHITECTURE.md` | Managed | architect | — | — |
| `docs/CONTEXT.md` | Hybrid | architect | — | — |
| `docs/DATA_MODEL.md` | Hybrid | architect | — | — |
| `docs/DECISIONS.md` | Hybrid | intent_translator | — | — |
| `docs/RUNBOOK.md` | Hybrid | template_librarian | governance_pack | 2026-04-02 |
| **Docs — Human** | | | | |
| `docs/ADR/` | Hybrid | stack_advisor, architect, migration_manager | — | — |
| `docs/PRD_FEATURES/` | Hybrid | intent_translator | — | — |
| **Project root** | | | | |
| `README.md` | Hybrid | docs_writer | — | — |
| `CHANGELOG.md` | Hybrid | release_manager | — | — |
| `CONTRIBUTING.md` | Human | — | governance_pack | 2026-04-02 |
| `REPO_MANIFEST.md` | Hybrid | repo_maintainer | — | 2026-04-02 |
| `AGENTS_CATALOG.md` | Managed | repo_maintainer | — | 2026-04-02 |
| **Design system** | | | | |
| `design-system/MASTER.md` | Managed | design_system_governor | — | — |
| `design-system/components/README.md` | Managed | design_system_governor | — | — |
| `design-system/pages/README.md` | Managed | design_system_governor | — | — |
| `design-system/decisions/` | Managed | design_system_governor | — | — |
| **GitHub** | | | | |
| `.github/PULL_REQUEST_TEMPLATE.md` | Human | — | governance_pack | 2026-04-02 |
| `.github/workflows/ui-governance.yml` | Human | — | — | — |
| **Runs (gitignored)** | | | | |
| `runs/` | Managed | god_orchestrator | — | — |
<!-- END_MANAGED -->

---

## Convención de headers en archivos Managed

Los archivos con `ownership=Managed` deben tener como primera línea:

```
<!-- Last-Generated: <ISO-8601 UTC> by=<agent_id> run=<run_id> -->
```

El `repo_maintainer` actualiza este header al final de cada run exitoso.
