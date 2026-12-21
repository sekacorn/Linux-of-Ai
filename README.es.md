<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.svg">
    <img src="assets/brand/logo-light.svg" alt="Linux of AI" width="360">
  </picture>
</h1>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <strong>Español</strong> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <strong>Infraestructura de IA libre, abierta y portable.</strong><br>
  Que abandonar cualquier proveedor de IA sea barato y demostrable.
</p>

> Este documento es un resumen traducido del [README](README.md) en inglés; en caso de diferencia, prevalece la versión en inglés. Última sincronización: 2026-12-21. Se agradecen mejoras de hablantes nativos.

> **Proyecto independiente.** Linux of AI es un proyecto de código abierto independiente y **no está afiliado, respaldado ni patrocinado por la Linux Foundation**. "Linux of AI" es un nombre descriptivo para un ecosistema abierto y portable de infraestructura de IA. No es un sistema operativo ni un kernel.

## Resumen

Los proveedores son donde las cosas se **ejecutan**; tu repositorio Git es donde se **definen**. Linux of AI son ocho paquetes de Python, cada uno utilizable por separado, para construir sistemas de IA inspeccionables, gobernados, medibles, reemplazables y no atrapados en un único proveedor.

### Los paquetes

| Proyecto | Paquete (última versión en PyPI) | Función |
|---|---|---|
| [AgentForge](https://github.com/sekacorn/AgentForge) | [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/) | Orquestación multiagente: enrutamiento de modelos, presupuestos, herramientas en sandbox, memoria portable, conectores MCP |
| [AgentPolicyPack](https://github.com/sekacorn/AgentPolicyPack) | [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/) | Políticas como código, deterministas y con denegación por defecto (fail-closed), para las acciones de los agentes |
| [AIAuditLog](https://github.com/sekacorn/AIAuditLog) | [![aiauditlog](https://img.shields.io/pypi/v/aiauditlog.svg?label=aiauditlog)](https://pypi.org/project/aiauditlog/) | Eventos de auditoría con evidencia de manipulación (JSON canónico RFC 8785, cadenas SHA-256) |
| [AIMeter](https://github.com/sekacorn/AIMeter) | [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/) | Uso, coste y coste por resultado exitoso |
| [ModelSwapBench](https://github.com/sekacorn/ModelSwapBench) | [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/) | Benchmarks de sustitución de modelos e informes de salida de proveedor |
| [OpenOntologyLite](https://github.com/sekacorn/OpenOntologyLite) | [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/) | Significado de negocio portable, con exportación JSON-LD (OpenOntologyLite envelope) |
| [PrivateAIStack](https://github.com/sekacorn/PrivateAIStack) | [![privateaistack](https://img.shields.io/pypi/v/privateaistack.svg?label=privateaistack)](https://pypi.org/project/privateaistack/) | Despliegue local primero: Ollama, RAG con PostgreSQL, revisión de código gobernada |
| [AI Infrastructure Suite](https://github.com/sekacorn/AI-Infrastructure-Suite) | [![ai-infrastructure-suite](https://img.shields.io/pypi/v/ai-infrastructure-suite.svg?label=ai-infrastructure-suite)](https://pypi.org/project/ai-infrastructure-suite/) | Un instalador, diagnósticos y el informe de salida de proveedor |

Todos los paquetes están en Beta, usan la licencia Apache-2.0, funcionan sin conexión por defecto y admiten Python 3.11 a 3.13.

### El informe de salida de proveedor: 12 vectores

`ai-suite exit-report` puntúa lo difícil que sería abandonar un proveedor en doce vectores, cada uno de 0 (más portable) a 100 (más dependiente, o sin evidencia):

políticas `policies` · prompts `prompts` · embeddings `embeddings` · ajustes finos `fine_tunes` · memoria `memory` · historial de auditoría `audit_history` · historial de costes `cost_history` · conectores de herramientas `tool_connectors` · identidades `identities` · ontología `ontology` · condiciones contractuales `contract_terms` · proveedores de modelos `model_providers`

Cada fila indica qué comprobaciones volvió a ejecutar el propio escáner y qué afirmaciones siguen siendo solo declaradas por el operador (attested). La suite nunca ejecuta un modelo. Las restauraciones se verifican contra perfiles simulados, deterministas y sin conexión, no contra restauraciones reales en un proveedor; las condiciones contractuales son siempre attested, y la evidencia solo declarada nunca puntúa 0. Consulta la [documentación del informe](https://github.com/sekacorn/AI-Infrastructure-Suite/blob/main/docs/exit-report.md) (en inglés).

### Qué entregó cada fase

| Fase | Entrega |
|---|---|
| 0 | Una auditoría de dependencia de cada paquete según los 12 vectores, más la guía rápida de salida de proveedor. |
| 1 | `ai-suite exit-report`: un informe de evidencias sin conexión, con esquemas versionados y afirmaciones vinculadas a digests. |
| 2 | La [demo de restauración con tres perfiles](examples/restore-demo/): puertas de contenido, comportamiento y reexportación verificadas contra simulaciones sin conexión con la forma de cada proveedor (provider-shaped offline fakes), incluida una migración encadenada. No es una restauración real en un proveedor. |
| 3a | Detección de dependencia en embeddings (`embedding-portability.v1`), puntuada a partir del texto fuente conservado y los digests de los vectores. |
| 3b | Re-embedding con modelos integrados, comparado mediante **concordancia de vecindarios** (neighborhood agreement, no calidad de búsqueda) frente a umbrales que declara el operador. |
| Proveedores de modelos | Rúbrica 2: un vector `model_providers` a partir de un inventario de proveedores y evidencia de benchmarks de alternativas probadas (`swap-evidence`). |
| 4a | Memoria de agente portable (`agent-memory.v1`): exportación, importación, cuarentena y revisión en AgentForge, exportación en PrivateAIStack y puntuación en la suite. |
| 4b | Conectores de herramientas MCP: aprobación por hash de definición, defensa contra "rug pulls" (definiciones de herramientas sustituidas en silencio), herramientas de Forge servidas con reglas de denegación por defecto, y un `tool-inventory.v1` en el que cada herramienta declara su backend (un backend exclusivo de un proveedor puntúa 75 o 100). |

## Inicio rápido

Genera un espacio de trabajo completo de salida de proveedor, sin conexión:

```bash
python scripts/create_vendor_exit_project.py my-ai-exit-check
cd my-ai-exit-check
python run.py
```

Usa datos ficticios y deterministas, solo necesita la biblioteca estándar de Python y no llama a ninguna API externa. Consulta la [guía del Quickstart Kit](docs/quickstart-kit.md) (en inglés).

## Instalación

```bash
pip install agentforge-oss
pip install privateaistack
pip install modelswapbench
pip install openontologylite
pip install agentpolicypack
pip install aiauditlog
pip install aimeter-oss
pip install ai-infrastructure-suite
```

`ai-infrastructure-suite` proporciona el instalador `ai-suite` y diagnósticos de compatibilidad. Cada proyecto se puede seguir instalando y usando por separado.

## Lo que no es

Linux of AI no es un modelo fundacional, ni un servicio de IA alojado, ni una certificación de cumplimiento normativo, ni una garantía legal. No sustituye la revisión humana en flujos de alto riesgo ni demuestra que una migración de modelo sea automáticamente segura.

## Más información (en inglés)

- [El ecosistema de un vistazo](README.md#ecosystem-at-a-glance): una tarjeta por paquete. Las puntuaciones de capacidades son una lectura cualitativa de la documentación publicada, no un benchmark ejecutado ni una certificación de cumplimiento.
- [Misión](README.md#the-mission), [el problema](README.md#the-problem) y [arquitectura](README.md#architecture)
- La [guía Start Here](docs/start-here.md) y la [demo de salida de proveedor](examples/vendor-exit-demo/)
- [Documentos de diseño](docs/)

## Seguridad

Avisos de seguridad publicados:

| Proyecto | Aviso | Afectadas | Corregido en |
|---|---|---|---|
| AgentForge | [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): las credenciales podían filtrarse en mensajes de excepción, trazas y logs | `agentforge-oss <= 0.5.5` | `0.5.6` |
| ModelSwapBench | [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): las credenciales en el `base_url` de un modelo se escribían en los artefactos de ejecución y en los logs | `modelswapbench <= 0.1.0b4` | `0.1.0b5` |
| PrivateAIStack | [GHSA-mhfj-hqw5-84h5](https://github.com/sekacorn/PrivateAIStack/security/advisories/GHSA-mhfj-hqw5-84h5): la configuración de URL aceptaba credenciales que podían llegar a los logs INFO | `privateaistack <= 0.2.0b2` | `0.2.0b3` |

Para informar de una vulnerabilidad, usa **Report a vulnerability** en la pestaña Security del repositorio correspondiente (informe privado de vulnerabilidades de GitHub), no un issue público. Consulta [SECURITY.md](SECURITY.md).

## Licencia

Todos los proyectos del ecosistema Linux of AI usan la **Apache License 2.0**, salvo que un repositorio indique explícitamente otra cosa.
