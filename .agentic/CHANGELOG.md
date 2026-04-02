# Framework Changelog — AgenticRepoBuilder

Registra cambios en definiciones de agentes, configuración del pipeline, constitución y scaffolding del framework.

Para cambios del proyecto target (código de aplicación), ver `CHANGELOG.md` en la raíz del repo.

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
Versionado: [Semantic Versioning](https://semver.org/)

---

<!-- BEGIN_MANAGED by=repo_maintainer -->
## [Unreleased]

## [v3.1.0] — 2026-04-02
### Added
- `repo_maintainer` agent (v1): mantiene REPO_MANIFEST.md, Last-Generated headers y .agentic/CHANGELOG.md
- `template_librarian` agent (v1): scaffoldea governance pack (RUNBOOK.md, CONTRIBUTING.md, CODEOWNERS, PR template, .env.example)
- `migration_manager` agent (v1): detecta breaking changes, produce migration ADRs y declara rutas de scripts
- Lossless Ingest Protocol en `intent_translator`: snapshot del PRD fuente, auto-create de annexes, verificación de cobertura, prd_ingest_report.md
- REPO_MANIFEST.md: tabla de ownership de archivos del repo (Managed / Hybrid / Human)
- AGENTS_CATALOG.md: catálogo de los 16 agentes activos
- `.agentic/CHANGELOG.md`: este archivo — changelog de framework separado del proyecto
- `docs/RUNBOOK.md`: template operacional del proyecto
- `docs/CONTEXT.md`: template de contexto técnico (generado por architect)
- `docs/DATA_MODEL.md`: template de data model (generado por architect)
- `docs/DECISIONS.md`: log de decisiones del pipeline
- `CONTRIBUTING.md`: guía de contribución
- `.github/PULL_REQUEST_TEMPLATE.md`: template de PR
- `.github/workflows/ui-governance.yml`: workflow de enforcement de UI governance
- `CODEOWNERS`: template de ownership
- `.env.example`: template de variables de entorno
- Hybrid ownership en CONSTITUTION.md Artículo 8
- Last-Generated header format en _CORE.md
- Design system scaffold en initializer para proyectos nuevos con UI

### Changed
- `settings.json`: `lossless_mode` → `true` (era false)
- `settings.json`: `auto_generate_project_runbook` → `true` (era false)
- `settings.json`: `conditional_agents.design_system_governor.trigger_on_ui_files` → `true` (era false)
- `god_orchestrator`: `repo_maintainer` y `migration_manager` agregados al pipeline

## [v3.0.0] — 2026-04-01
### Added
- Framework inicial: 13 agentes (god_orchestrator, initializer, intent_translator, context_curator, stack_advisor, architect, planner, implementer, qa_reviewer, security_reviewer, docs_writer, release_manager, design_system_governor)
- Pipeline de 13 fases con gate enforcement
- Run modes: AgentX, AgentL, AgentM
- Flow tiers: lean, standard, strict
- Managed block convention (BEGIN_MANAGED / END_MANAGED)
- CONSTITUTION.md con 8 artículos irrevocables
- _CORE.md: contrato universal para todos los agentes
- .agentic/settings.json con configuración completa
- docs/PRD.md template con managed block
- docs/PRD_FEATURES/ para annexes por feature
- docs/ARCHITECTURE.md template
- docs/ADR/ para Architecture Decision Records
- .ai/context/: CORE.md, STANDARDS.md, TESTING.md, SECURITY.md, PROJECT.md
- runs/ structure: artifacts, state, metrics por run
- design-system/ scaffold inicial
<!-- END_MANAGED -->
