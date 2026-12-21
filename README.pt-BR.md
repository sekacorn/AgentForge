# Forge (AgentForge)

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <strong>Português (Brasil)</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Plataforma de código aberto para orquestrar vários agentes, com controle de custos, segurança e governança embutidos.**

> Este documento é um resumo traduzido do [README](README.md) em inglês; em caso de divergência, vale a versão em inglês. Última sincronização: 2026-12-21. Melhorias de falantes nativos são bem-vindas.

Beta · Apache-2.0 · Python 3.11 a 3.13 · Versão mais recente: [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/)

## Visão geral

Forge permite construir, executar, otimizar e governar equipes de agentes de IA: um supervisor decompõe o objetivo e o distribui entre trabalhadores em paralelo, enquanto os custos são acompanhados, as ferramentas são limitadas e fica um rastro de auditoria verificável. O pacote no PyPI é `agentforge-oss` e é importado como `forge`. Funciona sem chave de API desde o início, com um provedor determinístico offline.

Este projeto faz parte do ecossistema [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) e pode ser usado de forma independente. Linux of AI é um projeto independente e não é afiliado, endossado nem patrocinado pela Linux Foundation.

## Recursos

- Orquestração multiagente (supervisor + trabalhadores em paralelo) e roteamento inteligente de modelos (`cost_optimized`, `quality_first`, `balanced`, `fixed`)
- Provedores: Anthropic, OpenAI, Amazon Bedrock, Ollama (ativação explícita), endpoints compatíveis com OpenAI e um provedor determinístico offline
- Verificação de orçamento antes da execução e limites por etapa; tokens e custo por execução, modelo e agente
- Sandbox de ferramentas (listas de permissão e bloqueio, timeouts, ferramentas perigosas negadas por padrão), RBAC, heurísticas contra injeção de prompt e mascaramento de PII
- Log de auditoria encadeado com SHA-256 que evidencia adulteração (`forge audit`) e governança com políticas como código
- Memória portável (`agent-memory.v1`): exportação, importação, quarentena e revisão
- Conectores de ferramentas MCP (extra `[mcp]`): aprovação por hash de definição, defesa contra rug pulls, ferramentas servidas com negação por padrão e `forge tools inventory`

## Instalação

```bash
pip install agentforge-oss
pip install "agentforge-oss[anthropic,openai]"
pip install "agentforge-oss[mcp]"
```

## Início rápido

```bash
forge run "Plan a product launch and calculate 15% of 3,400" --verbose
forge models
forge audit
forge memory export ./memory-export
forge mcp status
```

## Limitações

- Os provedores hospedados (Anthropic, OpenAI, Bedrock, compatíveis com OpenAI) são verificados no CI contra simulações offline com o formato de cada provedor (provider-shaped offline fakes), nunca contra contas reais.
- Forge oferece controles no nível da aplicação; não substitui o isolamento do sistema operacional ao executar código não confiável. Rode essas ferramentas em um contêiner ou microVM.
- Quando vários processos compartilham o mesmo arquivo de auditoria, coordenar as gravações é responsabilidade do operador.
- Beta: a API pode mudar antes da 1.0.

## Segurança

| Aviso | Afetadas | Corrigido em |
|---|---|---|
| [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): credenciais podiam vazar em mensagens de exceção, tracebacks e logs por meio de erros do provedor e URLs de requisição | `<= 0.5.5` | `0.5.6` |

Para relatar uma vulnerabilidade, use **Report a vulnerability** na aba Security (relato privado de vulnerabilidades do GitHub), não uma issue pública. Veja [SECURITY.md](SECURITY.md).

## Documentação completa (em inglês)

Os comandos, a configuração, a API e a lista completa de limitações estão no [README](README.md) em inglês.

## Licença

Distribuído sob a [Apache License 2.0](LICENSE).
