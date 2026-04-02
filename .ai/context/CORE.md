# CORE — Políticas Fundacionales del Proyecto

Este archivo define las políticas y principios que aplican a todo el proyecto y que todos los agentes deben respetar. Edítalo antes del primer run.

---

## Información del Proyecto

- **Nombre**: [COMPLETAR — nombre del proyecto]
- **Tipo**: [web app | API | CLI | data pipeline | mobile | desktop]
- **Audiencia**: [quiénes usarán esto]
- **Objetivo principal**: [qué problema resuelve]

---

## Convenciones de Nombres

- **Ramas git**: `feat/`, `fix/`, `chore/`, `docs/`
- **Commits**: Conventional Commits (`feat:`, `fix:`, `refactor:`, `chore:`)
- **Variables de entorno**: UPPER_SNAKE_CASE con prefijo del proyecto
- **Archivos**: kebab-case para archivos de config, convención del lenguaje para código

---

## Gestión de Secretos y Configuración

- **NUNCA** hardcodear API keys, passwords, connection strings, o tokens en el código.
- Todas las credenciales van en variables de entorno.
- Archivo `.env.example` con las variables requeridas (sin valores reales).
- Archivo `.env` siempre en `.gitignore`.

---

## Gestión de Errores

- Los errores deben ser capturados en el nivel apropiado y no silenciados.
- Los errores de usuario (4xx) deben tener mensajes descriptivos.
- Los errores del sistema (5xx) deben loguear el stack trace pero NO exponerlo al cliente.
- No usar `console.log` / `print` para debugging en código de producción — usar el logger configurado.

---

## Logging

- Formato: structured JSON en producción.
- Niveles: ERROR, WARN, INFO, DEBUG.
- Nunca loguear: passwords, tokens, PII (nombres completos, emails, IDs de documentos).

---

## Restricciones de Scope

- El agente implementer NUNCA escribe más de lo que el plan autoriza.
- Cualquier feature nueva → nuevo run con nuevo PRD.
- Refactors de código existente → slice separado, nunca mezclado con features.

---

## Control de Versiones

- Todos los cambios van a través del sistema de runs — no commits directos a `main`.
- El `release_manager` determina el version bump siguiendo SemVer.
- CHANGELOG.md es la fuente de verdad del historial.
