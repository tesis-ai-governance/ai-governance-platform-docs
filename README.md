# AI Governance Platform — Portal Visual y Guías Interactivas

Portal estático e interactivo para presentar la arquitectura de la plataforma de gobernanza de agentes de IA, su estimador de costos AWS, la consola navegable de demostración y las guías de integración (**Model**, **Tools** e **Identity**).

## Rol dentro del ecosistema de repositorios

Para evitar duplicaciones, la documentación y el código se reparten en repositorios con responsabilidades claras:

| Repositorio | Rol | Qué contiene |
|---|---|---|
| [`agentic-ai-governance-foundations`](https://github.com/enzo-loren/agentic-ai-governance-foundations) *(repositorio privado)* | **Fuente única de conocimiento y guía consultiva** | Fundamentos, aplicabilidad (`S1–S4`), assessment, guía de decisión, ficha de servicios AWS, matriz de integración (`GOV-021`) y catálogo de 72 controles (`CHK-*`). |
| [`agentic-ai-governance-platform`](https://github.com/enzo-loren/agentic-ai-governance-platform) *(repositorio privado)* | **Producto ejecutable e ingeniería** | Código real del Módulo A (`servicios`, `infra` CDK, `consola`), especificaciones en `insumo/` y pruebas. |
| [`agent-ai-governance-ui`](https://github.com/tesis-ai-governance/agent-ai-governance-ui) | **Referencia UX y vocabulario de consola** | Consola navegable con las secciones operativas (*Overview, Catalog, Connections, Rules, Activity, Approvals, Spending, Audit*). |
| **Este repositorio (`ai-governance-platform-docs`)** | **Portal visual y escaparate interactivo** | Vistas HTML/Cloudscape para reuniones, arquitectura explorable, estimador de costos y guías interactivas de integración. |

## Equivalencia de vocabulario

Las vistas interactivas y guías técnicas de este portal usan los códigos internos (`Conexión A / B / C`) que en la consola operativa corresponden a:

- **Integración de Model (`Model requests`)** = Conexión A (inferencia)
- **Integración de Tools (`Tool execution`)** = Conexión B (herramientas MCP / targets)
- **Integración de Identity (`User identity`)** = Conexión C (identidad de usuario final)

## Guías y vistas principales

- **Portada interactiva del portal:** [`index.html`](index.html)
- **Matriz de integración y semáforo MVP (`GOV-021`):** [`docs/matriz-integracion-mvp.md`](docs/matriz-integracion-mvp.md)
- **Arquitecturas por combinación de integraciones (Model / Tools / Identity):** [`docs/arquitecturas-por-conexion.md`](docs/arquitecturas-por-conexion.md) · Vistas: [`assets/arquitectura.html`](assets/arquitectura.html) y [`assets/arquitecturas-por-conexion.html`](assets/arquitecturas-por-conexion.html)
- **Guía de integración de Tools (multicloud):** [`docs/guia-conexion-b-tools.md`](docs/guia-conexion-b-tools.md) · Vista interactiva: [`assets/guia-conexion-b.html`](assets/guia-conexion-b.html)
- **Guía de integración de Identity (multicloud):** [`docs/guia-conexiones-identidad.md`](docs/guia-conexiones-identidad.md) · Vista interactiva: [`assets/guias-conexion.html`](assets/guias-conexion.html)
- **Arquitectura AWS auditada y costos:** [`docs/arquitectura-aws-auditada.md`](docs/arquitectura-aws-auditada.md) y [`docs/costos-aws-arquitectura.md`](docs/costos-aws-arquitectura.md)
- **Consola navegable (maqueta histórica):** [`assets/console.html`](assets/console.html)

## Desarrollo y verificación local

```bash
npm install
npm run build                        # Compila con Vite y actualiza assets de la consola
npm run check                        # Verifica sintaxis de assets/slices.js
npm run check:assets                 # Valida integridad del build de consola
node tests/connection-guide-qa.mjs   # QA de la guía interactiva de Identity (Conexión C)
node tests/connection-b-guide-qa.mjs # QA de la guía interactiva de Tools (Conexión B)
```
