# AI Governance Platform — Portal Visual y Guías Interactivas

Portal estático e interactivo para presentar la arquitectura de la plataforma de gobernanza de agentes de IA, su estimador de costos AWS, la consola navegable de demostración y las guías de conexión.

## Rol dentro del ecosistema de repositorios

Para evitar duplicaciones, la documentación y el código se reparten en tres repositorios con responsabilidades claras:

| Repositorio | Rol | Qué contiene |
|---|---|---|
| [`agentic-ai-governance-foundations`](https://github.com/enzo-loren/agentic-ai-governance-foundations) *(repositorio privado)* | **Fuente única de conocimiento y guía consultiva** | Fundamentos, aplicabilidad (`S1–S4`), catálogo de 72 controles (`CHK-*`) y guía consultiva/matriz `GOV-021` *(requiere merge de PR #3)*. |
| [`agentic-ai-governance-platform`](https://github.com/enzo-loren/agentic-ai-governance-platform) *(repositorio privado)* | **Producto ejecutable e ingeniería** | Código real del Módulo A (`servicios`, `infra` CDK, `consola`), especificaciones en `insumo/` y pruebas. |
| **Este repositorio (`ai-governance-platform-docs`)** | **Portal visual y escaparate interactivo** | Vistas HTML/Cloudscape para reuniones, arquitectura explorable, estimador de costos y guías interactivas de conexión. |

## Guías y vistas principales

- **Portada interactiva del portal:** [`index.html`](index.html)
- **Matriz de integración y semáforo MVP (`GOV-021`):** [`docs/matriz-integracion-mvp.md`](docs/matriz-integracion-mvp.md)
- **Arquitecturas por combinación de conexiones (A / A+B / A+C / A+B+C):** [`docs/arquitecturas-por-conexion.md`](docs/arquitecturas-por-conexion.md) · Vistas: [`assets/arquitectura.html`](assets/arquitectura.html) y [`assets/arquitecturas-por-conexion.html`](assets/arquitecturas-por-conexion.html)
- **Guía de Conexión B (tools MCP multicloud):** [`docs/guia-conexion-b-tools.md`](docs/guia-conexion-b-tools.md) · Vista interactiva: [`assets/guia-conexion-b.html`](assets/guia-conexion-b.html)
- **Guía de Conexión C (identidad multicloud):** [`docs/guia-conexiones-identidad.md`](docs/guia-conexiones-identidad.md) · Vista interactiva: [`assets/guias-conexion.html`](assets/guias-conexion.html)
- **Arquitectura AWS auditada y costos:** [`docs/arquitectura-aws-auditada.md`](docs/arquitectura-aws-auditada.md) y [`docs/costos-aws-arquitectura.md`](docs/costos-aws-arquitectura.md)
- **Consola navegable (maqueta):** [`assets/console.html`](assets/console.html)

## Desarrollo y verificación local

```bash
npm install
npm run build                        # Compila con Vite y actualiza assets de la consola
npm run check                        # Verifica sintaxis de assets/slices.js
npm run check:assets                 # Valida integridad del build de consola
node tests/connection-guide-qa.mjs   # QA de la guía interactiva de Conexión C
node tests/connection-b-guide-qa.mjs # QA de la guía interactiva de Conexión B
```
