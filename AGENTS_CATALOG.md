<!-- Last-Generated: 2026-04-02T00:00:00Z by=repo_maintainer run=initial -->
# Agents Catalog — AgenticRepoBuilder v3.1

Catálogo de los 16 agentes activos del pipeline. Para el contrato completo de cada agente ver `.claude/agents/<agent_id>.md`.

---

## Agentes del pipeline principal

| # | Agent ID | Archivo | Tier | Posición | Trigger |
|---|---|---|---|---|---|
| 1 | `god_orchestrator` | god_orchestrator.md | todos | Entry point | "Start a new run" |
| 2 | `initializer` | initializer.md | todos | Fase 0 — siempre primero | Dispatched por orchestrator |
| 3 | `intent_translator` | intent_translator.md | todos | Fase 1 — tras initializer | Dispatched por orchestrator |
| 4 | `context_curator` | context_curator.md | standard, strict | Fase 2 | Dispatched por orchestrator |
| 5 | `stack_advisor` | stack_advisor.md | standard, strict | Fase 3 — si no hay ADR-0002 | Dispatched por orchestrator |
| 6 | `architect` | architect.md | standard, strict | Fase 4 | Dispatched por orchestrator |
| 7 | `planner` | planner.md | standard, strict | Fase 5 | Dispatched por orchestrator |
| 8 | `migration_manager` | migration_manager.md | strict | Fase 5.5 — si hay breaking changes | PRD signals: "breaking", "migrate", "v2", etc. |
| 9 | `implementer` | implementer.md | todos | Fase 6 — por slice | Dispatched por orchestrator (1 vez por slice) |
| 10 | `design_system_governor` | design_system_governor.md | condicional | Fase 6.5 — post-implementer | `trigger_on_ui_files=true` en settings |
| 11 | `qa_reviewer` | qa_reviewer.md | todos | Fase 7 | Dispatched por orchestrator |
| 12 | `security_reviewer` | security_reviewer.md | strict, condicional | Fase 7.5 | Tier strict O keywords en PRD |
| 13 | `docs_writer` | docs_writer.md | todos | Fase 8 | Dispatched por orchestrator |
| 14 | `repo_maintainer` | repo_maintainer.md | todos | Fase 8.5 — post-docs | Dispatched por orchestrator tras docs_writer |
| 15 | `release_manager` | release_manager.md | standard, strict | Fase 9 — terminal | Dispatched por orchestrator si QA=PASS |
| 16 | `template_librarian` | template_librarian.md | strict (new project), on-demand | Condicional | Strict tier nuevo proyecto O solicitud explícita |

---

## Detalle por agente

### god_orchestrator
- **Misión**: Orquestar el pipeline completo PRD→Code→Release en 13 fases
- **Inputs clave**: `docs/PRD.md`, `.agentic/CONSTITUTION.md`, `.agentic/settings.json`
- **Outputs clave**: `runs/<id>/state/run.json`, `tier_decision.md`, `dispatch_signals.md`
- **Gates**: Enforces approval en AgentL/AgentM; auto-aprueba en AgentX

### initializer
- **Misión**: Validar PRD, resolver contexto del proyecto, producir cuestionario de calibración
- **Inputs clave**: `docs/PRD.md`, `.agentic/settings.json`
- **Outputs clave**: `initializer_report.md`, `calibration_questions.md`
- **Hard blocker**: PRD no existe o es solo placeholder

### intent_translator
- **Misión**: Clasificar intake (new_prd | prd_update | not_prd), extraer requisitos REQ-NNN con criterios de aceptación, ejecutar Lossless Ingest Protocol
- **Inputs clave**: `docs/PRD.md`, `.agentic/settings.json`
- **Outputs clave**: `intent.md`, `prd_ingest_report.md`, `prd_delta.md`, annexes en `docs/PRD_FEATURES/`
- **Lossless mode**: Snapshot del PRD fuente, auto-create de annexes si >5 secciones o >1500 palabras, cobertura mínima

### context_curator
- **Misión**: Ensamblar minimal context pack desde `.ai/context/` para agentes downstream
- **Inputs clave**: `.ai/context/CORE.md`, `STANDARDS.md`, `TESTING.md`
- **Outputs clave**: `context_pack.md` (<2000 palabras), update de `.ai/context/PROJECT.md`
- **Tier**: standard, strict

### stack_advisor
- **Misión**: Proponer 2-3 opciones de stack, recomendar una, registrar en ADR-0002
- **Inputs clave**: `docs/PRD.md`, `intent.md`
- **Outputs clave**: `stack_options.md`, `docs/ADR/0002-stack-selection.md`
- **Condición**: Solo si no existe ADR-0002

### architect
- **Misión**: Producir ARCHITECTURE.md con mapa de componentes, flujos de datos, contratos API
- **Inputs clave**: `docs/PRD.md`, `docs/ADR/0002-stack-selection.md`, `intent.md`
- **Outputs clave**: `docs/ARCHITECTURE.md`, `docs/ADR/0003-architecture.md`
- **Hard blocker**: ADR-0002 no existe

### planner
- **Misión**: Descomponer arquitectura en slices implementables (≤8 archivos, ≥1 test, ≥1 criterio verificable)
- **Inputs clave**: `docs/ARCHITECTURE.md`, `intent.md`
- **Outputs clave**: `plan.md` con N slices ordenados

### migration_manager
- **Misión**: Detectar breaking changes, producir ADR de migración, declarar rutas de migration scripts
- **Inputs clave**: `docs/PRD.md`, `docs/ARCHITECTURE.md`, `intent.md`
- **Outputs clave**: `docs/ADR/<NNN>-migration-<slug>.md`
- **Tier**: strict / cuando PRD contiene señales de breaking change
- **Hard blocker**: Operación irreversible sin rollback strategy

### implementer
- **Misión**: Implementar exactamente un slice del plan — código de producción, tests, configuración
- **Inputs clave**: `plan.md` (slice específico), `docs/ARCHITECTURE.md`
- **Outputs clave**: archivos del slice, `diff_summary.md`
- **Regla clave**: ÚNICO agente que escribe código de aplicación. Sin stubs. Sin TODOs.

### design_system_governor
- **Misión**: Establecer y mantener design system vivo; auditar UI post-implementación
- **Inputs clave**: `docs/PRD.md`, `design-system/MASTER.md`
- **Outputs clave**: `design-system/MASTER.md`, `ui_governance_report.md`
- **Modos**: document, figma, audit-only
- **Condición**: `trigger_on_ui_files=true` en settings (default: true desde v3.1)

### qa_reviewer
- **Misión**: Ejecutar todos los quality gates (lint, test, typecheck), detectar stubs, verificar scope
- **Inputs clave**: `diff_summary.md`, `plan.md`, `.agentic/settings.json`
- **Outputs clave**: `qa_report.md` (PASS | FAIL)
- **Stub detection**: throw Error("not implemented"), 501, pass, TODO en datos

### security_reviewer
- **Misión**: Revisar cambios por secretos hardcodeados, injection, auth gaps, exposición de datos
- **Inputs clave**: `diff_summary.md`, `.ai/context/SECURITY.md`
- **Outputs clave**: `security_report.md` (PASS | FAIL, findings por severidad)
- **Condición**: Tier strict, O keywords PRD: auth, password, token, secret, api_key, payment

### docs_writer
- **Misión**: Actualizar documentación para reflejar lo implementado (README, docs, runbook)
- **Inputs clave**: `diff_summary.md`, `plan.md`
- **Outputs clave**: `docs_report.md`, docs actualizados

### repo_maintainer
- **Misión**: Mantener REPO_MANIFEST.md, Last-Generated headers, .agentic/CHANGELOG.md
- **Inputs clave**: `diff_summary.md`, `REPO_MANIFEST.md`
- **Outputs clave**: `REPO_MANIFEST.md` actualizado, `.agentic/CHANGELOG.md` (appended)

### release_manager
- **Misión**: Verificar gates, determinar version bump, actualizar CHANGELOG.md, producir release notes
- **Inputs clave**: `qa_report.md` (PASS), `diff_summary.md`, `tier_decision.md`
- **Outputs clave**: `release_notes.md`, `CHANGELOG.md` (prepended), `run.json` (gate_status=approved)
- **Hard blocker**: QA no es PASS; security_report no es PASS en strict tier

### template_librarian
- **Misión**: Scaffoldear governance pack (RUNBOOK.md, CONTRIBUTING.md, CODEOWNERS, PR template, .env.example)
- **Inputs clave**: `docs/PRD.md`, `.agentic/settings.json`
- **Outputs clave**: archivos de governance (solo si no existen o tienen BEGIN_MANAGED)
- **Condición**: Strict tier en proyecto nuevo, o bajo demanda

---

## Cadena de dispatch por tier

```
lean:
  initializer → intent_translator → implementer → qa_reviewer → docs_writer → repo_maintainer

standard:
  initializer → intent_translator → context_curator → stack_advisor¹ → architect →
  planner → implementer → design_system_governor² → qa_reviewer →
  docs_writer → repo_maintainer → release_manager

strict:
  standard + context_curator + stack_advisor + migration_manager³ + security_reviewer + template_librarian⁴

¹ Solo si no existe ADR-0002
² Solo si ui_governance.trigger_on_ui_files=true
³ Solo si PRD tiene señales de breaking change
⁴ Solo si es proyecto nuevo
```

---

## Shared foundation

Todos los agentes referencian `@_CORE.md` que define:
- Universal Identity Protocol
- Metrics format (`runs/<id>/metrics/<agent_id>.json`)
- Blocker classification (hard_blocker | soft_blocker)
- Decision recording format
- File ownership model (Managed | Hybrid | Human)
- Anti-hallucination rules (7 universales)
- Execution modes (AgentX | AgentL | AgentM)
- Flow tiers (lean | standard | strict)
