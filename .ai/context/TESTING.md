# TESTING — Estrategia de Testing

Edita este archivo con la estrategia de testing de tu proyecto. El `qa_reviewer` y el `implementer` usan este archivo como referencia.

---

## Stack de Testing

- **Framework de tests**: [COMPLETAR — e.g., Jest, Vitest, pytest, Go test]
- **Mocking**: [COMPLETAR — e.g., Jest mocks, unittest.mock, testify/mock]
- **Coverage tool**: [COMPLETAR — e.g., Istanbul/c8, coverage.py, go cover]
- **E2E** (si aplica): [COMPLETAR — e.g., Playwright, Cypress, ninguno]

---

## Comandos

```bash
# Correr todos los tests
[COMPLETAR — e.g., npm test | pytest | go test ./...]

# Correr tests con coverage
[COMPLETAR — e.g., npm test -- --coverage | pytest --cov | go test -cover ./...]

# Correr tests en watch mode (desarrollo)
[COMPLETAR — e.g., npm test -- --watch | pytest -f]
```

---

## Cobertura Objetivo

- **Target mínimo**: 80% de cobertura en líneas
- **Target para lógica de negocio crítica**: 90%+
- **Exclusiones**: archivos de configuración, migrations, generated code

---

## Pirámide de Testing

### Unit Tests (mayoritarios — ~70% del total)
- Testean una función/clase/método en aislamiento.
- Los external services (DB, APIs, file system) son SIEMPRE mockeados.
- Deben ser rápidos: <10ms por test.
- Ubicación: `tests/unit/` o co-located con el código (`*.test.ts`, `_test.go`).

### Integration Tests (~20%)
- Testean la interacción entre componentes.
- Pueden usar bases de datos de test reales o contenedores.
- Ubicación: `tests/integration/`.

### E2E Tests (~10%, si aplica)
- Testean flujos completos desde la perspectiva del usuario.
- Solo para happy paths críticos.
- Ubicación: `tests/e2e/`.

---

## Convenciones de Tests

### Estructura de cada test (AAA Pattern)
```
// Arrange — preparar el estado
// Act — ejecutar la acción a testear
// Assert — verificar el resultado esperado
```

### Nomenclatura
- Describe: `[NombreClase/Función]`
- It/Test: `[should/returns] [comportamiento esperado] [when/given condición]`

Ejemplos:
```
✅ "UserService: should return 404 when user not found"
✅ "validateEmail: returns false when input lacks @ symbol"
❌ "test1"
❌ "works correctly"
```

### Tests obligatorios por función pública
1. **Happy path**: input válido → output esperado
2. **Error path**: input inválido → error/excepción esperada
3. **Edge cases**: valores límite, strings vacíos, null/undefined cuando aplica

---

## Lo que NO se mockea

- La lógica de negocio propia — se testea directamente.
- Los types y validaciones de schema — se testea con inputs reales.

## Lo que SIEMPRE se mockea en unit tests

- Base de datos (usar in-memory o mock del ORM)
- APIs externas (HTTP clients, SDKs de terceros)
- File system
- Reloj del sistema (Date.now(), datetime.now()) cuando el tiempo importa
- Variables de entorno de producción

---

## CI Gates (obligatorios para release)

1. Todos los tests pasan (`npm test` / `pytest` / `go test`)
2. Cobertura ≥ 80% (o el target configurado)
3. No tests skipped sin razón documentada
