# Contribuir a este proyecto

## Flujo de trabajo

1. Crear branch desde `main`:
   ```bash
   git checkout -b feat/mi-feature
   ```

2. Si tu cambio agrega funcionalidad → actualizar `docs/PRD.md` primero.

3. Iniciar el pipeline:
   ```
   "Start a new run"
   ```
   El `god_orchestrator` crea el plan, implementa y verifica automáticamente.

4. Cuando QA pase → crear PR.

5. PR requiere aprobación de al menos 1 revisor.

---

## Convenciones de commits

Usamos [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add user authentication
fix: resolve null pointer on empty cart
docs: update API reference
chore: upgrade dependencies
refactor: extract payment service
test: add coverage for checkout flow
```

---

## Gates de calidad

El pipeline verifica automáticamente:
- **Lint** — código formateado según convenciones
- **Typecheck** — sin errores de tipos
- **Tests** — todos pasan, cobertura mínima 80%
- **Design system** — sin valores visuales hardcodeados

**No se aprueba ningún PR si los gates fallan.**

---

## Estructura del PRD

Para agregar una feature:
1. Editar `docs/PRD.md` con la descripción de la feature
2. Para features grandes: crear `docs/PRD_FEATURES/<slug>.md`
3. Iniciar run: el pipeline extrae requirements automáticamente

---

## ¿Algo se bloqueó?

Revisar:
```
runs/<project_id>/<run_id>/artifacts/questions.md
```

Responder la pregunta y decir:
```
"Continue the run — the answer is: [respuesta]"
```

---

## Reporte de bugs

Abrir un issue con:
- Descripción del comportamiento esperado vs. actual
- Pasos para reproducir
- Logs relevantes (sin credenciales)
