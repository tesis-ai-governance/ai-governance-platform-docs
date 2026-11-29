# Matriz de integración y semáforo MVP (`GOV-021`)

> **Fuente canónica:** Esta matriz está alineada con [`docs/referencia/matriz-integracion.md`](https://github.com/enzo-loren/agentic-ai-governance-foundations/blob/main/docs/referencia/matriz-integracion.md) en `agentic-ai-governance-foundations` *(repositorio privado del equipo)* y complementa las guías existentes de [Tools (`Tool execution`)](guia-conexion-b-tools.md) e [Identity (`User identity`)](guia-conexiones-identidad.md).

## Punto de partida consultivo (3 preguntas)

1. **¿Dónde corre el agente?** Dentro de AWS con AgentCore, dentro de AWS fuera de AgentCore (EKS, ECS, Lambda, EC2) o fuera de AWS (`inter-AWS`).
2. **¿Qué protocolo/API usa para invocar el modelo?** Librería compatible con **OpenAI Chat Completions** (soportada en MVP) o un contrato distinto (como **Anthropic API**).
3. **¿Dónde factura el modelo?** En **Amazon Bedrock** (conciliación FinOps directa en **Spending**) o en un proveedor externo.

## Semáforo de dificultad y alcance MVP

| Color | Significado | Criterio |
|---|---|---|
| **Verde** | **Ideal / MVP directo** | Integración de **Model** directa mediante `BASE_URL` y credencial del agente en AgentCore (`intra-AWS`), con facturación consistente en Bedrock y menor esfuerzo operativo. |
| **Naranjo** | **Posible con fricción / esfuerzo medio** | Técnicamente viable con el diseño actual, pero agrega trabajo de red/despliegue (`intra-AWS` fuera de AgentCore o `inter-AWS`) o fricción FinOps por cambio de proveedor. |
| **Rojo** | **Fuera del MVP** | Exige cambios de protocolo no soportados todavía en la plataforma (p. ej. Anthropic API nativa), refactor invasivo del agente o integraciones complejas no comprometidas en el MVP. |

## Matriz unificada (`intra-AWS` e `inter-AWS`)

| Escenario | Ámbito | Dónde corre el agente | Protocolo / librería LLM | Proveedor de inferencia | Integraciones aplicables (`Connections`) | Impacto FinOps (`Spending`) | Dificultad | Semáforo y alcance MVP |
|---|---|---|---|---|---|---|---|---|
| **E1 · Referencia AWS** | `Intra-AWS` | Amazon Bedrock AgentCore | OpenAI Chat Completions | Amazon Bedrock | Model, Model + Tools*, Model + Identity, Model + Tools* + Identity | Conciliación directa en cuenta AWS | Baja | **Verde · En MVP (ideal)** |
| **E2 · AWS sin AgentCore** | `Intra-AWS` | EKS, ECS, Lambda o EC2 | OpenAI Chat Completions | Amazon Bedrock | Model (Tools* e Identity opcionales) | Conciliación directa en cuenta AWS | Baja–media | **Naranjo · En MVP (requiere red/IAM y registro/escaneo)** |
| **E3 · AWS + proveedor externo** | `Intra-AWS` | AgentCore o EKS/ECS/Lambda/EC2 | OpenAI Chat Completions | Proveedor externo (no Bedrock) | Model (Tools* e Identity opcionales) | Diferencia de tarifas y conciliación externa | Media | **Naranjo · Posible con fricción FinOps** |
| **E4 · Agente externo + Bedrock** | `Inter-AWS` | Otra nube (Azure/GCP) u *on-prem* | OpenAI Chat Completions | Amazon Bedrock (vía gateway) | Model (Tools vía OpenAPI e Identity si propaga access token JWT compatible) | Conciliación en AWS; latencia/red externa | Media–alta | **Naranjo · Mayor complejidad** |
| **E5 · Agente externo + proveedor externo** | `Inter-AWS` | Otra nube u *on-prem* | OpenAI Chat Completions | Proveedor externo | Model (Identity opcional con access token JWT compatible) | Facturación fragmentada fuera de AWS | Alta | **Rojo · Fuera de MVP** |
| **E6 · Protocolo no OpenAI (p. ej. Anthropic API)** | `Intra-AWS` o `Inter-AWS` | Cualquier runtime | Anthropic API u otro contrato | Bedrock o proveedor externo | No soportado en Model hoy | Independiente del proveedor | Alta | **Rojo · Fuera de MVP** |
| **E7 · Tools locales sin extracción** | `Intra-AWS` o `Inter-AWS` | Cualquier runtime | OpenAI Chat Completions | Bedrock | Model o Model + Identity (sin Tools) | Igual que E1/E2 | Baja/media en Model; media–alta para Tools | **Según runtime para Model / Identity (Verde en AgentCore, Naranjo en otros) / Rojo para Tools sin refactor** |
| **E8 · Sistemas privados críticos / red cerrada** | `Inter-AWS` o VPC aislada | On-prem / VPC sin salida | Cualquier protocolo | Cualquier proveedor | Model + Tools* + Identity *(requiere red privada/PrivateLink + Approvals pendiente de SP-04/SP-05)* | Costo adicional de endpoints VPC | Alta | **Rojo · Fuera de MVP** |

*\*Nota sobre la integración de Tools en el MVP (D-03):* En el alcance inicial del MVP, **Tools** (`Tool execution`) cubre targets **AWS Lambda** y **OpenAPI**; los servidores MCP remotos y los sistemas privados críticos quedan fuera del MVP inicial. *(Equivalencia técnica histórica: Model = Conexión A, Tools = Conexión B, Identity = Conexión C).*
