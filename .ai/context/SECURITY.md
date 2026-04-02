# SECURITY — Requerimientos de Seguridad

Edita este archivo con los requerimientos de seguridad específicos de tu proyecto. El `security_reviewer` usa este archivo como referencia autoritativa para sus escaneos.

---

## Nivel de Compliance Requerido

- [ ] Sin compliance específico (aplicación interna / personal)
- [ ] OWASP Top 10 básico (aplicación web pública)
- [ ] GDPR (datos de usuarios europeos)
- [ ] HIPAA (datos de salud)
- [ ] PCI-DSS (procesamiento de pagos)
- [ ] SOC 2 (SaaS B2B)

**Nivel actual**: [COMPLETAR]

---

## Autenticación y Autorización

- **Estrategia de auth**: [COMPLETAR — e.g., JWT + refresh tokens, Sessions, OAuth2]
- **Proveedor**: [COMPLETAR — e.g., Auth0, Supabase Auth, custom]
- **Roles y permisos**: [COMPLETAR — e.g., admin/user/viewer, RBAC, ABAC]

### Reglas obligatorias:
- Todas las rutas de API deben validar autenticación excepto las explícitamente públicas.
- Los tokens JWT deben tener expiración ≤24h para access tokens.
- Los refresh tokens deben ser rotados en cada uso.
- Nunca almacenar passwords en texto plano — usar bcrypt/argon2 con cost factor ≥12.

---

## Secretos y Credenciales

**Patrones prohibidos en código** (el security_reviewer escanea por estos):
- Strings que contengan: `password`, `secret`, `api_key`, `token`, `credential` asignados a valores hardcoded
- Claves en formato: `sk-`, `pk-`, `Bearer ` seguido de valor literal
- Connection strings con credenciales embebidas

**Regla**: TODA credencial va en variable de entorno. Ver `.env.example`.

---

## Validación de Input

- Todos los inputs de usuario deben ser validados antes de ser procesados.
- Usar validación en el servidor — nunca confiar solo en validación del cliente.
- Para APIs: validar contra schema (Zod, Pydantic, etc.) en cada endpoint.
- Sanitizar inputs antes de queries a base de datos.

---

## Inyección (SQL, Command, etc.)

- **NUNCA** construir queries SQL por concatenación de strings.
- Usar queries parametrizadas o ORMs para toda interacción con base de datos.
- No ejecutar comandos del sistema con input de usuario.

---

## Exposición de Datos

- Los errores del sistema (5xx) nunca incluyen stack traces en la respuesta al cliente.
- Los logs nunca incluyen: passwords, tokens, PII, números de tarjeta.
- Las respuestas de API nunca incluyen campos internos (IDs de base de datos internos, campos `_internal`, etc.) a menos que sea intencional.

---

## Configuración Segura

- CORS: configurar explícitamente los orígenes permitidos. Nunca `*` en producción.
- Headers de seguridad: HSTS, X-Content-Type-Options, X-Frame-Options, CSP.
- Debug mode: NUNCA habilitado en producción.
- HTTPS: obligatorio en producción.

---

## Dependencias

- Escanear dependencias con `npm audit` / `pip-audit` / `cargo audit` antes de cada release.
- No instalar dependencias con vulnerabilidades críticas conocidas.
- Mantener dependencias actualizadas — no usar versiones EOL.

---

## Clasificación de Findings del Security Reviewer

| Severidad | Ejemplos | Acción |
|---|---|---|
| **critical** | Hardcoded secrets, SQLi, auth bypass | Bloquea release — fix obligatorio |
| **high** | Missing input validation, debug mode en prod, CORS * | Fix antes de release recomendado |
| **medium** | Info exposure menor, header de seguridad faltante | Track y fix en próximo sprint |
