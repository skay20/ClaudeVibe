# Runbook — [PROJECT_NAME]
<!-- Last-Generated: [COMPLETAR] by=template_librarian run=[COMPLETAR] -->

> Documento operacional del proyecto. Completar los campos [COMPLETAR] antes del primer deploy.

---

## Descripción del sistema

[COMPLETAR: qué hace este sistema, quién lo usa, qué problema resuelve]

---

## Stack técnico

[COMPLETAR: lenguaje, framework, base de datos, infraestructura, versiones]

---

## Entornos

| Entorno | URL | Branch | Deploys |
|---|---|---|---|
| Producción | [COMPLETAR] | main | Manual / CD |
| Staging | [COMPLETAR] | staging | Auto en PR merge |
| Desarrollo | http://localhost:[COMPLETAR] | feature/* | Local |

---

## Comandos de operación

```bash
# Instalar dependencias
[COMPLETAR]

# Levantar en desarrollo
[COMPLETAR]

# Correr tests
[COMPLETAR]

# Typecheck
[COMPLETAR]

# Lint
[COMPLETAR]

# Build de producción
[COMPLETAR]
```

---

## Variables de entorno requeridas

Ver `.env.example` para la lista completa.

```bash
cp .env.example .env
# Completar los valores en .env
```

---

<!-- BEGIN_MANAGED by=template_librarian -->
## Pipeline de desarrollo (AgenticRepoBuilder)

Este proyecto usa el pipeline multi-agente AgenticRepoBuilder.

**Para iniciar un run:**
1. Escribir el PRD en `docs/PRD.md`
2. Decir: `"Start a new run"` o `"Start a new run in AgentX mode"`
3. El `god_orchestrator` orquesta el resto

**Estructura de runs:**
```
runs/<project_id>/<run_id>/
  artifacts/    ← plan.md, diff_summary.md, qa_report.md, etc.
  state/        ← run.json
  metrics/      ← <agent_id>.json por cada agente
```

**Si el pipeline se bloquea:**
```
runs/<project_id>/<run_id>/artifacts/questions.md
```
Leer ese archivo, responder la pregunta y decir:
`"Continue the run — the answer is: [respuesta]"`
<!-- END_MANAGED -->

---

## Troubleshooting

### Tests fallan
[COMPLETAR]

### Build falla
[COMPLETAR]

### Base de datos no conecta
[COMPLETAR]

---

## Contacto y escalation

| Rol | Contacto | Canal |
|---|---|---|
| Tech Lead | [COMPLETAR] | [COMPLETAR] |
| DevOps | [COMPLETAR] | [COMPLETAR] |
| On-call | [COMPLETAR] | [COMPLETAR] |
