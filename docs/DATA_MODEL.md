# Data Model — [PROJECT_NAME]
<!-- Last-Generated: [COMPLETAR] by=architect run=[COMPLETAR] -->

> Generado por el `architect` agent. Describe entidades, relaciones y esquema de base de datos.

---

## Entidades principales

<!-- BEGIN_MANAGED by=architect -->
[Generado por architect agent en base a PRD y stack seleccionado]

### Ejemplo de formato esperado:

```
Entity: User
Fields:
  - id: UUID (PK)
  - email: string (unique, not null)
  - created_at: timestamp
  - updated_at: timestamp

Relations:
  - has_many: Orders
  - belongs_to: Organization
```
<!-- END_MANAGED -->

---

## Diagrama de relaciones (ERD)

[COMPLETAR: diagrama en Mermaid o enlace a herramienta externa]

```mermaid
erDiagram
    USER {
        uuid id PK
        string email
        timestamp created_at
    }
```

---

## Índices

| Tabla | Columna(s) | Tipo | Justificación |
|---|---|---|---|
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

---

## Estrategia de migraciones

- Herramienta: [COMPLETAR]
- Directorio: `migrations/`
- Convención de nombres: `<timestamp>_<descripcion>.sql`
- Rollback: [COMPLETAR — automático / manual / no soportado]

---

## Datos de seed / fixtures

- Seed de desarrollo: [COMPLETAR]
- Fixtures de test: [COMPLETAR]

---

## Política de retención de datos

[COMPLETAR: cuánto tiempo se retienen los datos, qué se purga y cuándo]
