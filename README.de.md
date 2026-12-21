# Forge (AgentForge)

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.ar.md">العربية</a>
</p>

**Open-Source-Plattform für die Orchestrierung mehrerer Agenten, mit eingebautem Kostenbewusstsein, Sicherheit und Governance.**

> Dieses Dokument ist eine übersetzte Zusammenfassung der englischen [README](README.md); maßgeblich ist die englische Fassung. Zuletzt abgeglichen: 2026-12-21. Verbesserungen von Muttersprachlern sind willkommen.

Beta · Apache-2.0 · Python 3.11 bis 3.13 · Neueste Version: [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/)

## Überblick

Mit Forge bauen, betreiben, optimieren und steuern Teams mehrere zusammenarbeitende KI-Agenten: Ein Supervisor zerlegt das Ziel und verteilt es auf parallel arbeitende Worker, während Kosten erfasst, Werkzeuge beschränkt und ein überprüfbarer Audit-Trail geführt wird. Das PyPI-Paket heißt `agentforge-oss`, importiert wird es als `forge`. Dank eines deterministischen Offline-Providers läuft es sofort ohne API-Schlüssel.

Dieses Projekt gehört zum Ökosystem [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) und ist auch einzeln nutzbar. Linux of AI ist ein unabhängiges Projekt und steht in keiner Verbindung zur Linux Foundation; es wird von ihr weder unterstützt noch gesponsert.

## Funktionen

- Multi-Agenten-Orchestrierung (Supervisor + parallele Worker) und intelligentes Modell-Routing (`cost_optimized`, `quality_first`, `balanced`, `fixed`)
- Provider: Anthropic, OpenAI, Amazon Bedrock, Ollama (ausdrückliche Aktivierung), OpenAI-kompatible Endpunkte und ein deterministischer Offline-Provider
- Budgetprüfung vor dem Start und Obergrenzen pro Schritt; Tokens und Kosten pro Lauf, Modell und Agent
- Werkzeug-Sandbox (Erlaubnis- und Sperrlisten, Zeitlimits, gefährliche Werkzeuge standardmäßig gesperrt), RBAC, Heuristiken gegen Prompt-Injection und Schwärzung personenbezogener Daten
- Manipulationserkennbares Audit-Log mit SHA-256-Kette (`forge audit`) und Governance per Policy-as-Code
- Portables Gedächtnis (`agent-memory.v1`): Export, Import, Quarantäne und Prüfung
- MCP-Werkzeug-Konnektoren (Extra `[mcp]`): Freigabe per Definitions-Hash, Schutz vor Rug Pulls, Bereitstellung von Werkzeugen mit Standardablehnung und `forge tools inventory`

## Installation

```bash
pip install agentforge-oss
pip install "agentforge-oss[anthropic,openai]"
pip install "agentforge-oss[mcp]"
```

## Schnellstart

```bash
forge run "Plan a product launch and calculate 15% of 3,400" --verbose
forge models
forge audit
forge memory export ./memory-export
forge mcp status
```

## Grenzen

- Gehostete Provider (Anthropic, OpenAI, Bedrock, OpenAI-kompatibel) werden in der CI gegen Offline-Nachbildungen in Provider-Form (provider-shaped offline fakes) geprüft, nie gegen echte Anbieterkonten.
- Forge bietet Kontrollen auf Anwendungsebene; es ersetzt keine Isolation auf Betriebssystemebene beim Ausführen nicht vertrauenswürdigen Codes. Führen Sie solche Werkzeuge in einem Container oder einer microVM aus.
- Teilen sich mehrere Prozesse eine Audit-Datei, liegt die Koordination der Schreibzugriffe beim Betreiber.
- Beta: Die API kann sich vor 1.0 noch ändern.

## Sicherheit

| Hinweis | Betroffen | Behoben in |
|---|---|---|
| [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): Zugangsdaten konnten über Provider-Fehler und Anfrage-URLs in Ausnahmemeldungen, Tracebacks und Logs gelangen | `<= 0.5.5` | `0.5.6` |

Melden Sie eine Schwachstelle über **Report a vulnerability** im Security-Tab (private Schwachstellenmeldung von GitHub), nicht über ein öffentliches Issue. Siehe [SECURITY.md](SECURITY.md).

## Vollständige Dokumentation (Englisch)

Befehle, Konfiguration, API und die vollständige Liste der Grenzen stehen in der englischen [README](README.md).

## Lizenz

Veröffentlicht unter der [Apache License 2.0](LICENSE).
