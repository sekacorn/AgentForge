# Forge (AgentForge)

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <strong>Français</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Plateforme open source d'orchestration multi-agents, avec maîtrise des coûts, sécurité et gouvernance intégrées.**

> Ce document est un résumé traduit du [README](README.md) anglais ; en cas de divergence, la version anglaise fait foi. Dernière synchronisation : 2026-12-21. Les améliorations de locuteurs natifs sont les bienvenues.

Beta · Apache-2.0 · Python 3.11 à 3.13 · Dernière version : [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/)

## Présentation

Forge permet de construire, d'exécuter, d'optimiser et de gouverner des équipes d'agents d'IA : un superviseur décompose l'objectif et le répartit entre des agents exécutants en parallèle, tandis que les coûts sont suivis, les outils restreints et une piste d'audit vérifiable conservée. Le paquet PyPI s'appelle `agentforge-oss` et s'importe sous le nom `forge`. Il fonctionne sans clé d'API dès l'installation grâce à un fournisseur déterministe hors ligne.

Ce projet fait partie de l'écosystème [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) et s'utilise aussi seul. Linux of AI est un projet indépendant, ni affilié à la Linux Foundation, ni approuvé, ni parrainé par elle.

## Fonctionnalités

- Orchestration multi-agents (superviseur + exécutants en parallèle) et routage intelligent des modèles (`cost_optimized`, `quality_first`, `balanced`, `fixed`)
- Fournisseurs : Anthropic, OpenAI, Amazon Bedrock, Ollama (activation explicite), points de terminaison compatibles OpenAI et un fournisseur déterministe hors ligne
- Contrôle du budget avant exécution et plafonds par étape ; jetons et coûts par exécution, par modèle et par agent
- Bac à sable pour les outils (listes d'autorisation et de refus, délais, outils dangereux refusés par défaut), RBAC, heuristiques contre l'injection de prompts et masquage des données personnelles
- Journal d'audit chaîné en SHA-256 à preuve de falsification (`forge audit`) et gouvernance par politiques en tant que code
- Mémoire portable (`agent-memory.v1`) : export, import, quarantaine et revue
- Connecteurs d'outils MCP (extra `[mcp]`) : approbation par empreinte de définition, défense contre les rug pulls, exposition d'outils avec refus par défaut et `forge tools inventory`

## Installation

```bash
pip install agentforge-oss
pip install "agentforge-oss[anthropic,openai]"
pip install "agentforge-oss[mcp]"
```

## Démarrage rapide

```bash
forge run "Plan a product launch and calculate 15% of 3,400" --verbose
forge models
forge audit
forge memory export ./memory-export
forge mcp status
```

## Limites

- Les fournisseurs hébergés (Anthropic, OpenAI, Bedrock, compatibles OpenAI) sont vérifiés en CI par rapport à des simulations hors ligne reproduisant leur forme (provider-shaped offline fakes), jamais avec de vrais comptes.
- Forge fournit des contrôles au niveau applicatif ; il ne remplace pas l'isolation du système d'exploitation pour exécuter du code non fiable. Exécutez ces outils dans un conteneur ou une microVM.
- Lorsque plusieurs processus partagent un même fichier d'audit, la coordination des écritures incombe à l'opérateur.
- Beta : l'API peut encore changer avant la 1.0.

## Sécurité

| Avis | Versions concernées | Corrigé dans |
|---|---|---|
| [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): des identifiants pouvaient fuiter dans les messages d'exception, les tracebacks et les journaux via les erreurs des fournisseurs et les URL de requête | `<= 0.5.5` | `0.5.6` |

Pour signaler une vulnérabilité, utilisez **Report a vulnerability** dans l'onglet Security (signalement privé de vulnérabilités de GitHub), et non une issue publique. Voir [SECURITY.md](SECURITY.md).

## Documentation complète (en anglais)

Les commandes, la configuration, l'API et la liste complète des limites figurent dans le [README](README.md) anglais.

## Licence

Distribué sous [Apache License 2.0](LICENSE).
