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
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <strong>Freie, offene und portable KI-Infrastruktur.</strong><br>
  Damit der Wechsel weg von jedem KI-Anbieter günstig und nachweisbar wird.
</p>

> Dieses Dokument ist eine übersetzte Zusammenfassung der englischen [README](README.md); maßgeblich ist die englische Fassung. Zuletzt abgeglichen: 2026-12-21. Verbesserungen von Muttersprachlern sind willkommen.

> **Unabhängiges Projekt.** Linux of AI ist ein unabhängiges Open-Source-Projekt und steht in **keiner Verbindung zur Linux Foundation; es wird von ihr weder unterstützt noch gesponsert**. „Linux of AI“ ist ein beschreibender Name für ein offenes, portables Ökosystem für KI-Infrastruktur. Es ist weder ein Betriebssystem noch ein Kernel.

## Überblick

Anbieter sind der Ort, an dem Dinge **laufen**; Ihr Git-Repository ist der Ort, an dem sie **definiert** werden. Linux of AI besteht aus acht Python-Paketen, die jeweils einzeln nutzbar sind, und hilft beim Aufbau von KI-Systemen, die prüfbar, gesteuert, messbar und austauschbar sind und nicht an einen einzigen Anbieter gebunden bleiben.

### Die Pakete

| Projekt | Paket (neueste Version auf PyPI) | Aufgabe |
|---|---|---|
| [AgentForge](https://github.com/sekacorn/AgentForge) | [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/) | Multi-Agenten-Orchestrierung: Modell-Routing, Budgets, Werkzeuge in der Sandbox, portables Gedächtnis, MCP-Konnektoren |
| [AgentPolicyPack](https://github.com/sekacorn/AgentPolicyPack) | [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/) | Deterministische Policy-as-Code mit Standardablehnung (fail-closed) für Aktionen von Agenten |
| [AIAuditLog](https://github.com/sekacorn/AIAuditLog) | [![aiauditlog](https://img.shields.io/pypi/v/aiauditlog.svg?label=aiauditlog)](https://pypi.org/project/aiauditlog/) | Manipulationserkennbare Audit-Ereignisse (kanonisches JSON nach RFC 8785, SHA-256-Ketten) |
| [AIMeter](https://github.com/sekacorn/AIMeter) | [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/) | Nutzung, Kosten und Kosten pro erfolgreichem Ergebnis |
| [ModelSwapBench](https://github.com/sekacorn/ModelSwapBench) | [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/) | Benchmarks für den Modellaustausch und Berichte zum Anbieterwechsel |
| [OpenOntologyLite](https://github.com/sekacorn/OpenOntologyLite) | [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/) | Portable fachliche Bedeutung, mit JSON-LD-Export (OpenOntologyLite envelope) |
| [PrivateAIStack](https://github.com/sekacorn/PrivateAIStack) | [![privateaistack](https://img.shields.io/pypi/v/privateaistack.svg?label=privateaistack)](https://pypi.org/project/privateaistack/) | Local-first-Bereitstellung: Ollama, RAG mit PostgreSQL, gesteuerte Code-Reviews |
| [AI Infrastructure Suite](https://github.com/sekacorn/AI-Infrastructure-Suite) | [![ai-infrastructure-suite](https://img.shields.io/pypi/v/ai-infrastructure-suite.svg?label=ai-infrastructure-suite)](https://pypi.org/project/ai-infrastructure-suite/) | Ein Installer, Diagnosen und der Bericht zum Anbieterwechsel |

Alle Pakete sind im Beta-Stadium, stehen unter der Apache-2.0-Lizenz, arbeiten standardmäßig offline und unterstützen Python 3.11 bis 3.13.

### Der Bericht zum Anbieterwechsel: 12 Vektoren

`ai-suite exit-report` bewertet in zwölf Vektoren, wie schwer der Wechsel weg von einem Anbieter wäre, jeweils von 0 (am portabelsten) bis 100 (am stärksten gebunden, oder kein Nachweis):

Richtlinien `policies` · Prompts `prompts` · Embeddings `embeddings` · Feinabstimmungen `fine_tunes` · Gedächtnis `memory` · Audit-Historie `audit_history` · Kostenhistorie `cost_history` · Werkzeug-Konnektoren `tool_connectors` · Identitäten `identities` · Ontologie `ontology` · Vertragsbedingungen `contract_terms` · Modellanbieter `model_providers`

Jede Zeile gibt an, welche Prüfungen der Scanner selbst erneut ausgeführt hat und welche Aussagen nur vom Betreiber erklärt bleiben (attested). Die Suite führt nie ein Modell aus. Wiederherstellungen werden gegen deterministische Offline-Simulationsprofile geprüft, nicht durch echte Wiederherstellungen bei einem Anbieter; Vertragsbedingungen sind immer attested, und nur erklärte Nachweise erhalten nie 0 Punkte. Siehe die [Dokumentation des Berichts](https://github.com/sekacorn/AI-Infrastructure-Suite/blob/main/docs/exit-report.md) (Englisch).

### Was jede Phase geliefert hat

| Phase | Ergebnis |
|---|---|
| 0 | Ein Abhängigkeits-Audit jedes Pakets entlang der 12 Vektoren sowie der Schnellstart zum Anbieterwechsel. |
| 1 | `ai-suite exit-report`: ein Offline-Nachweisbericht mit versionierten Schemas und an Digests gebundenen Aussagen. |
| 2 | Die [Wiederherstellungs-Demo mit drei Profilen](examples/restore-demo/): Prüfungen von Inhalt, Verhalten und erneutem Export, verifiziert gegen Offline-Nachbildungen in der Form der jeweiligen Anbieter (provider-shaped offline fakes), einschließlich einer verketteten Migration. Es ist keine echte Wiederherstellung bei einem Anbieter. |
| 3a | Erkennung von Embedding-Abhängigkeit (`embedding-portability.v1`), bewertet anhand des aufbewahrten Quelltexts und der Digests der Vektoren. |
| 3b | Neu-Embedding mit eingebauten Modellen, verglichen über **Nachbarschaftsübereinstimmung** (neighborhood agreement, nicht Suchqualität) mit vom Betreiber festgelegten Schwellenwerten. |
| Modellanbieter | Bewertungsschema 2: ein Vektor `model_providers` auf Basis eines Anbieterverzeichnisses und von Benchmark-Nachweisen getesteter Alternativen (`swap-evidence`). |
| 4a | Portables Agenten-Gedächtnis (`agent-memory.v1`): Export, Import, Quarantäne und Prüfung in AgentForge, Export in PrivateAIStack, Bewertung in der Suite. |
| 4b | MCP-Werkzeug-Konnektoren: Freigabe per Definitions-Hash, Schutz vor „Rug Pulls“ (unbemerkt ausgetauschte Werkzeugdefinitionen), Bereitstellung von Forge-Werkzeugen unter Regeln mit Standardablehnung, und ein `tool-inventory.v1`, in dem jedes Werkzeug sein Backend angibt (ein anbieterexklusives Backend erhält 75 oder 100 Punkte). |

## Schnellstart

Erzeugen Sie einen vollständigen Offline-Arbeitsbereich für den Anbieterwechsel:

```bash
python scripts/create_vendor_exit_project.py my-ai-exit-check
cd my-ai-exit-check
python run.py
```

Er nutzt deterministische, fiktive Daten, benötigt nur die Python-Standardbibliothek und ruft keine externen APIs auf. Siehe den [Quickstart-Kit-Leitfaden](docs/quickstart-kit.md) (Englisch).

## Installation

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

`ai-infrastructure-suite` stellt den Installer `ai-suite` und Kompatibilitätsdiagnosen bereit. Jedes Projekt bleibt einzeln installier- und nutzbar.

## Was es nicht ist

Linux of AI ist weder ein Foundation-Modell noch ein gehosteter KI-Dienst, weder eine Compliance-Zertifizierung noch eine rechtliche Garantie. Es ersetzt keine menschliche Prüfung in Hochrisiko-Abläufen und beweist nicht, dass ein Modellwechsel automatisch sicher ist.

## Mehr erfahren (Englisch)

- [Das Ökosystem auf einen Blick](README.md#ecosystem-at-a-glance): eine Karte pro Paket. Die Fähigkeitswerte sind eine qualitative Einschätzung der veröffentlichten Dokumentation, kein ausgeführter Benchmark und keine Compliance-Zertifizierung.
- [Mission](README.md#the-mission), [das Problem](README.md#the-problem) und [Architektur](README.md#architecture)
- Der [Start-Here-Leitfaden](docs/start-here.md) und die [Demo zum Anbieterwechsel](examples/vendor-exit-demo/)
- [Designdokumente](docs/)

## Sicherheit

Veröffentlichte Sicherheitshinweise:

| Projekt | Hinweis | Betroffen | Behoben in |
|---|---|---|---|
| AgentForge | [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): Zugangsdaten konnten in Ausnahmemeldungen, Tracebacks und Logs gelangen | `agentforge-oss <= 0.5.5` | `0.5.6` |
| ModelSwapBench | [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): Zugangsdaten in der `base_url` eines Modells wurden in Laufartefakte und Logs geschrieben | `modelswapbench <= 0.1.0b4` | `0.1.0b5` |
| PrivateAIStack | [GHSA-mhfj-hqw5-84h5](https://github.com/sekacorn/PrivateAIStack/security/advisories/GHSA-mhfj-hqw5-84h5): URL-Einstellungen akzeptierten Zugangsdaten, die in INFO-Logs gelangen konnten | `privateaistack <= 0.2.0b2` | `0.2.0b3` |

Melden Sie eine Schwachstelle über **Report a vulnerability** im Security-Tab des jeweiligen Repositorys (private Schwachstellenmeldung von GitHub), nicht über ein öffentliches Issue. Siehe [SECURITY.md](SECURITY.md).

## Lizenz

Alle Projekte im Linux-of-AI-Ökosystem stehen unter der **Apache License 2.0**, sofern ein Repository nicht ausdrücklich etwas anderes angibt.
