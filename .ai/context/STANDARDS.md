# STANDARDS — Estándares de Código

Edita este archivo con los estándares específicos de tu proyecto antes del primer run. Los agentes (especialmente `implementer`) leerán este archivo como referencia autoritativa.

---

## Lenguaje y Framework

- **Lenguaje principal**: [COMPLETAR — e.g., TypeScript 5.x, Python 3.12, Go 1.22]
- **Framework**: [COMPLETAR — e.g., Next.js 14, FastAPI, Gin]
- **Runtime**: [COMPLETAR — e.g., Node.js 20 LTS, Python 3.12, Go 1.22]

---

## Formateo y Linting

- **Formatter**: [COMPLETAR — e.g., Prettier, Black, gofmt]
- **Linter**: [COMPLETAR — e.g., ESLint, Ruff, golangci-lint]
- **Config**: [ubicación del archivo de config, e.g., `.eslintrc.json`, `pyproject.toml`]

Regla: el código debe pasar lint y format sin warnings antes de cada commit.

---

## Estructura de Archivos

```
[COMPLETAR con la estructura esperada de tu proyecto]

Ejemplo para Next.js:
src/
  app/           ← App Router pages
  components/    ← Componentes React compartidos
  lib/           ← Utilidades y lógica de negocio
  types/         ← TypeScript interfaces y types
tests/
  unit/          ← Tests unitarios
  integration/   ← Tests de integración
```

---

## Convenciones de Código

### Nomenclatura
- **Funciones/métodos**: camelCase (JS/TS), snake_case (Python), camelCase (Go)
- **Clases/interfaces**: PascalCase (todos los lenguajes)
- **Constantes**: UPPER_SNAKE_CASE
- **Archivos de componente**: PascalCase.tsx (React), kebab-case.py (Python)

### Funciones
- Cada función tiene una sola responsabilidad.
- Máximo 40 líneas por función — si es más larga, refactorizar.
- Parámetros: máximo 4 parámetros; si necesita más, usar un objeto/dict.

### Imports
- Imports agrupados: 1) stdlib, 2) third-party, 3) internos — separados por línea en blanco.
- No imports wildcard (`import *`).
- Solo importar lo que se usa.

### Comentarios
- El código debe ser autoexplicativo. Los comentarios explican el "por qué", no el "qué".
- No comentar código muerto — eliminarlo.
- JSDoc/docstrings para todas las funciones públicas.

---

## TypeScript (si aplica)

- `strict: true` en tsconfig.json — obligatorio.
- No usar `any` — usar `unknown` si el tipo es genuinamente desconocido.
- Interfaces sobre types para objetos de dominio.
- Inferencia de tipos cuando es obvio; anotación explícita cuando no lo es.

---

## Python (si aplica)

- Type hints en todas las funciones públicas.
- `mypy` con `strict=true` — objetivo.
- Dataclasses o Pydantic para estructuras de datos.
- f-strings sobre `.format()` o concatenación.

---

## Testing

Ver `.ai/context/TESTING.md` para estrategia completa.

Mínimo por archivo de código:
- 1 test por función/método público.
- 1 happy path test.
- 1 error path test.
