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
  <strong>Français</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <strong>Une infrastructure d'IA libre, ouverte et portable.</strong><br>
  Pour que quitter n'importe quel fournisseur d'IA soit peu coûteux et démontrable.
</p>

> Ce document est un résumé traduit du [README](README.md) anglais ; en cas de divergence, la version anglaise fait foi. Dernière synchronisation : 2026-12-21. Les améliorations de locuteurs natifs sont les bienvenues.

> **Projet indépendant.** Linux of AI est un projet open source indépendant ; il n'est **ni affilié à la Linux Foundation, ni approuvé, ni parrainé par elle**. « Linux of AI » est un nom descriptif pour un écosystème ouvert et portable d'infrastructure d'IA. Ce n'est ni un système d'exploitation ni un noyau.

## Présentation

Les fournisseurs sont l'endroit où les choses **s'exécutent** ; votre dépôt Git est l'endroit où elles sont **définies**. Linux of AI regroupe huit paquets Python, chacun utilisable seul, pour construire des systèmes d'IA inspectables, gouvernés, mesurables, remplaçables et non captifs d'un seul fournisseur.

### Les paquets

| Projet | Paquet (dernière version sur PyPI) | Rôle |
|---|---|---|
| [AgentForge](https://github.com/sekacorn/AgentForge) | [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/) | Orchestration multi-agents : routage des modèles, budgets, outils en bac à sable, mémoire portable, connecteurs MCP |
| [AgentPolicyPack](https://github.com/sekacorn/AgentPolicyPack) | [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/) | Politiques en tant que code, déterministes et refusant par défaut (fail-closed), pour les actions des agents |
| [AIAuditLog](https://github.com/sekacorn/AIAuditLog) | [![aiauditlog](https://img.shields.io/pypi/v/aiauditlog.svg?label=aiauditlog)](https://pypi.org/project/aiauditlog/) | Événements d'audit à preuve de falsification (JSON canonique RFC 8785, chaînes SHA-256) |
| [AIMeter](https://github.com/sekacorn/AIMeter) | [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/) | Usage, coût et coût par résultat réussi |
| [ModelSwapBench](https://github.com/sekacorn/ModelSwapBench) | [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/) | Bancs d'essai de remplacement de modèles et rapports de sortie de fournisseur |
| [OpenOntologyLite](https://github.com/sekacorn/OpenOntologyLite) | [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/) | Sens métier portable, avec un export JSON-LD (OpenOntologyLite envelope) |
| [PrivateAIStack](https://github.com/sekacorn/PrivateAIStack) | [![privateaistack](https://img.shields.io/pypi/v/privateaistack.svg?label=privateaistack)](https://pypi.org/project/privateaistack/) | Déploiement local d'abord : Ollama, RAG sur PostgreSQL, revue de code gouvernée |
| [AI Infrastructure Suite](https://github.com/sekacorn/AI-Infrastructure-Suite) | [![ai-infrastructure-suite](https://img.shields.io/pypi/v/ai-infrastructure-suite.svg?label=ai-infrastructure-suite)](https://pypi.org/project/ai-infrastructure-suite/) | Un installateur, des diagnostics et le rapport de sortie de fournisseur |

Tous les paquets sont en Beta, sous licence Apache-2.0, fonctionnent hors ligne par défaut et prennent en charge Python 3.11 à 3.13.

### Le rapport de sortie de fournisseur : 12 vecteurs

`ai-suite exit-report` évalue la difficulté de quitter un fournisseur selon douze vecteurs, chacun de 0 (le plus portable) à 100 (le plus captif, ou sans preuve) :

politiques `policies` · prompts `prompts` · embeddings `embeddings` · ajustements fins `fine_tunes` · mémoire `memory` · historique d'audit `audit_history` · historique des coûts `cost_history` · connecteurs d'outils `tool_connectors` · identités `identities` · ontologie `ontology` · clauses contractuelles `contract_terms` · fournisseurs de modèles `model_providers`

Chaque ligne indique quelles vérifications le scanner a lui-même relancées et quelles affirmations restent seulement déclarées par l'opérateur (attested). La suite n'exécute jamais de modèle. Les restaurations sont vérifiées par rapport à des profils simulés, déterministes et hors ligne, et non par de vraies restaurations chez un fournisseur ; les clauses contractuelles sont toujours attested, et une preuve seulement déclarée n'obtient jamais 0. Voir la [documentation du rapport](https://github.com/sekacorn/AI-Infrastructure-Suite/blob/main/docs/exit-report.md) (en anglais).

### Ce que chaque phase a livré

| Phase | Livrable |
|---|---|
| 0 | Un audit de dépendance de chaque paquet selon les 12 vecteurs, plus le guide de démarrage rapide de sortie de fournisseur. |
| 1 | `ai-suite exit-report` : un rapport de preuves hors ligne, avec des schémas versionnés et des affirmations liées à des empreintes (digests). |
| 2 | La [démo de restauration à trois profils](examples/restore-demo/) : contrôles du contenu, du comportement et de la réexportation vérifiés par rapport à des simulations hors ligne reproduisant la forme de chaque fournisseur (provider-shaped offline fakes), y compris une migration en chaîne. Ce n'est pas une vraie restauration chez un fournisseur. |
| 3a | Détection de la dépendance des embeddings (`embedding-portability.v1`), évaluée à partir du texte source conservé et des empreintes des vecteurs. |
| 3b | Ré-embedding avec des modèles intégrés, comparé par **concordance de voisinage** (neighborhood agreement, et non qualité de recherche) à des seuils déclarés par l'opérateur. |
| Fournisseurs de modèles | Rubrique 2 : un vecteur `model_providers` fondé sur un inventaire des fournisseurs et sur des preuves de banc d'essai d'alternatives testées (`swap-evidence`). |
| 4a | Mémoire d'agent portable (`agent-memory.v1`) : export, import, quarantaine et revue dans AgentForge, export dans PrivateAIStack, évaluation dans la suite. |
| 4b | Connecteurs d'outils MCP : approbation par empreinte de définition, défense contre les « rug pulls » (définitions d'outils remplacées en silence), outils Forge exposés avec des règles de refus par défaut, et un `tool-inventory.v1` dans lequel chaque outil déclare son backend (un backend propre à un fournisseur obtient 75 ou 100). |

## Démarrage rapide

Générez un espace de travail complet de sortie de fournisseur, hors ligne :

```bash
python scripts/create_vendor_exit_project.py my-ai-exit-check
cd my-ai-exit-check
python run.py
```

Il utilise des données fictives et déterministes, ne nécessite que la bibliothèque standard de Python et n'appelle aucune API externe. Voir le [guide du Quickstart Kit](docs/quickstart-kit.md) (en anglais).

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

`ai-infrastructure-suite` fournit l'installateur `ai-suite` et des diagnostics de compatibilité. Chaque projet reste installable et utilisable seul.

## Ce que ce n'est pas

Linux of AI n'est ni un modèle de fondation, ni un service d'IA hébergé, ni une certification de conformité, ni une garantie juridique. Il ne remplace pas la revue humaine dans les flux à haut risque et ne prouve pas qu'une migration de modèle est automatiquement sûre.

## En savoir plus (en anglais)

- [L'écosystème en un coup d'œil](README.md#ecosystem-at-a-glance) : une fiche par paquet. Les notes de capacités sont une lecture qualitative de la documentation publiée, ni un banc d'essai exécuté ni une certification de conformité.
- [Mission](README.md#the-mission), [le problème](README.md#the-problem) et [architecture](README.md#architecture)
- Le [guide Start Here](docs/start-here.md) et la [démo de sortie de fournisseur](examples/vendor-exit-demo/)
- [Documents de conception](docs/)

## Sécurité

Avis de sécurité publiés :

| Projet | Avis | Versions concernées | Corrigé dans |
|---|---|---|---|
| AgentForge | [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5) : des identifiants pouvaient fuiter dans les messages d'exception, les tracebacks et les journaux | `agentforge-oss <= 0.5.5` | `0.5.6` |
| ModelSwapBench | [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5) : des identifiants présents dans le `base_url` d'un modèle étaient écrits dans les artefacts d'exécution et les journaux | `modelswapbench <= 0.1.0b4` | `0.1.0b5` |
| PrivateAIStack | [GHSA-mhfj-hqw5-84h5](https://github.com/sekacorn/PrivateAIStack/security/advisories/GHSA-mhfj-hqw5-84h5) : les paramètres d'URL acceptaient des identifiants susceptibles d'apparaître dans les journaux INFO | `privateaistack <= 0.2.0b2` | `0.2.0b3` |

Pour signaler une vulnérabilité, utilisez **Report a vulnerability** dans l'onglet Security du dépôt concerné (signalement privé de vulnérabilités de GitHub), et non une issue publique. Voir [SECURITY.md](SECURITY.md).

## Licence

Tous les projets de l'écosystème Linux of AI sont sous **Apache License 2.0**, sauf mention contraire explicite dans un dépôt.
