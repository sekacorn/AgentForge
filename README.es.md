# Forge (AgentForge)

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

**Plataforma de código abierto para orquestar múltiples agentes, con control de costes, seguridad y gobernanza integrados.**

> Este documento es un resumen traducido del [README](README.md) en inglés; en caso de diferencia, prevalece la versión en inglés. Última sincronización: 2026-12-21. Se agradecen mejoras de hablantes nativos.

Beta · Apache-2.0 · Python 3.11 a 3.13 · Última versión: [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/)

## Resumen

Forge permite construir, ejecutar, optimizar y gobernar equipos de agentes de IA: un supervisor descompone el objetivo y lo reparte entre trabajadores en paralelo, mientras se registran los costes, se limitan las herramientas y queda un rastro de auditoría verificable. El paquete en PyPI es `agentforge-oss` y se importa como `forge`. Funciona sin clave de API desde el primer momento gracias a un proveedor determinista sin conexión.

Este proyecto forma parte del ecosistema [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) y se puede usar por separado. Linux of AI es un proyecto independiente y no está afiliado, respaldado ni patrocinado por la Linux Foundation.

## Funciones

- Orquestación multiagente (supervisor + trabajadores en paralelo) y enrutamiento inteligente de modelos (`cost_optimized`, `quality_first`, `balanced`, `fixed`)
- Proveedores: Anthropic, OpenAI, Amazon Bedrock, Ollama (activación explícita), endpoints compatibles con OpenAI y un proveedor determinista sin conexión
- Comprobación de presupuesto antes de ejecutar y límites por paso; tokens y coste por ejecución, modelo y agente
- Sandbox de herramientas (listas de permitidas y denegadas, tiempos límite, herramientas peligrosas denegadas por defecto), RBAC, heurísticas contra inyección de prompts y redacción de PII
- Registro de auditoría encadenado con SHA-256 que evidencia manipulaciones (`forge audit`) y gobernanza con políticas como código
- Memoria portable (`agent-memory.v1`): exportación, importación, cuarentena y revisión
- Conectores de herramientas MCP (extra `[mcp]`): aprobación por hash de definición, defensa contra rug pulls, herramientas servidas con denegación por defecto y `forge tools inventory`

## Instalación

```bash
pip install agentforge-oss
pip install "agentforge-oss[anthropic,openai]"
pip install "agentforge-oss[mcp]"
```

## Inicio rápido

```bash
forge run "Plan a product launch and calculate 15% of 3,400" --verbose
forge models
forge audit
forge memory export ./memory-export
forge mcp status
```

## Limitaciones

- Los proveedores alojados (Anthropic, OpenAI, Bedrock, compatibles con OpenAI) se verifican en CI contra simulaciones sin conexión con la forma de cada proveedor (provider-shaped offline fakes), nunca contra cuentas reales.
- Forge ofrece controles a nivel de aplicación; no sustituye el aislamiento del sistema operativo al ejecutar código no confiable. Ejecuta esas herramientas en un contenedor o una microVM.
- Si varios procesos comparten un mismo archivo de auditoría, coordinar las escrituras es responsabilidad del operador.
- Beta: la API puede cambiar antes de la 1.0.

## Seguridad

| Aviso | Afectadas | Corregido en |
|---|---|---|
| [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): las credenciales podían filtrarse en mensajes de excepción, trazas y logs a través de errores del proveedor y URL de solicitud | `<= 0.5.5` | `0.5.6` |

Para informar de una vulnerabilidad, usa **Report a vulnerability** en la pestaña Security (informe privado de vulnerabilidades de GitHub), no un issue público. Consulta [SECURITY.md](SECURITY.md).

## Documentación completa (en inglés)

Los comandos, la configuración, la API y la lista completa de limitaciones están en el [README](README.md) en inglés.

## Licencia

Distribuido bajo la [Apache License 2.0](LICENSE).
