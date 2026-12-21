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
  <strong>Português (Brasil)</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <strong>Infraestrutura de IA livre, aberta e portável.</strong><br>
  Para que sair de qualquer fornecedor de IA seja barato e comprovável.
</p>

> Este documento é um resumo traduzido do [README](README.md) em inglês; em caso de divergência, vale a versão em inglês. Última sincronização: 2026-12-21. Melhorias de falantes nativos são bem-vindas.

> **Projeto independente.** Linux of AI é um projeto de código aberto independente e **não é afiliado, endossado nem patrocinado pela Linux Foundation**. "Linux of AI" é um nome descritivo para um ecossistema aberto e portável de infraestrutura de IA. Não é um sistema operacional nem um kernel.

## Visão geral

Os fornecedores são onde as coisas **rodam**; o seu repositório Git é onde elas são **definidas**. Linux of AI são oito pacotes Python, cada um utilizável de forma independente, para construir sistemas de IA inspecionáveis, governados, mensuráveis, substituíveis e não presos a um único fornecedor.

### Os pacotes

| Projeto | Pacote (versão mais recente no PyPI) | Papel |
|---|---|---|
| [AgentForge](https://github.com/sekacorn/AgentForge) | [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/) | Orquestração multiagente: roteamento de modelos, orçamentos, ferramentas em sandbox, memória portável, conectores MCP |
| [AgentPolicyPack](https://github.com/sekacorn/AgentPolicyPack) | [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/) | Políticas como código, determinísticas e com negação por padrão (fail-closed), para as ações dos agentes |
| [AIAuditLog](https://github.com/sekacorn/AIAuditLog) | [![aiauditlog](https://img.shields.io/pypi/v/aiauditlog.svg?label=aiauditlog)](https://pypi.org/project/aiauditlog/) | Eventos de auditoria com evidência de adulteração (JSON canônico RFC 8785, cadeias SHA-256) |
| [AIMeter](https://github.com/sekacorn/AIMeter) | [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/) | Uso, custo e custo por resultado bem-sucedido |
| [ModelSwapBench](https://github.com/sekacorn/ModelSwapBench) | [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/) | Benchmarks de substituição de modelos e relatórios de saída de fornecedor |
| [OpenOntologyLite](https://github.com/sekacorn/OpenOntologyLite) | [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/) | Significado de negócio portável, com exportação JSON-LD (OpenOntologyLite envelope) |
| [PrivateAIStack](https://github.com/sekacorn/PrivateAIStack) | [![privateaistack](https://img.shields.io/pypi/v/privateaistack.svg?label=privateaistack)](https://pypi.org/project/privateaistack/) | Implantação local em primeiro lugar: Ollama, RAG com PostgreSQL, revisão de código governada |
| [AI Infrastructure Suite](https://github.com/sekacorn/AI-Infrastructure-Suite) | [![ai-infrastructure-suite](https://img.shields.io/pypi/v/ai-infrastructure-suite.svg?label=ai-infrastructure-suite)](https://pypi.org/project/ai-infrastructure-suite/) | Um instalador, diagnósticos e o relatório de saída de fornecedor |

Todos os pacotes estão em Beta, usam a licença Apache-2.0, funcionam offline por padrão e suportam Python 3.11 a 3.13.

### O relatório de saída de fornecedor: 12 vetores

`ai-suite exit-report` pontua o quão difícil seria sair de um fornecedor em doze vetores, cada um de 0 (mais portável) a 100 (mais dependente, ou sem evidência):

políticas `policies` · prompts `prompts` · embeddings `embeddings` · ajustes finos `fine_tunes` · memória `memory` · histórico de auditoria `audit_history` · histórico de custos `cost_history` · conectores de ferramentas `tool_connectors` · identidades `identities` · ontologia `ontology` · termos contratuais `contract_terms` · provedores de modelos `model_providers`

Cada linha informa quais verificações o próprio scanner executou novamente e quais afirmações continuam apenas declaradas pelo operador (attested). A suíte nunca executa um modelo. As restaurações são verificadas contra perfis simulados, determinísticos e offline, não contra restaurações reais em um fornecedor; os termos contratuais são sempre attested, e evidência apenas declarada nunca pontua 0. Veja a [documentação do relatório](https://github.com/sekacorn/AI-Infrastructure-Suite/blob/main/docs/exit-report.md) (em inglês).

### O que cada fase entregou

| Fase | Entrega |
|---|---|
| 0 | Uma auditoria de dependência de cada pacote nos 12 vetores, mais o guia rápido de saída de fornecedor. |
| 1 | `ai-suite exit-report`: um relatório de evidências offline, com esquemas versionados e afirmações vinculadas a digests. |
| 2 | A [demo de restauração com três perfis](examples/restore-demo/): portões de conteúdo, comportamento e reexportação verificados contra simulações offline com o formato de cada provedor (provider-shaped offline fakes), incluindo uma migração encadeada. Não é uma restauração real em um fornecedor. |
| 3a | Detecção de dependência em embeddings (`embedding-portability.v1`), pontuada a partir do texto-fonte retido e dos digests dos vetores. |
| 3b | Re-embedding com modelos embutidos, comparado por **concordância de vizinhança** (neighborhood agreement, não qualidade de busca) com limites declarados pelo operador. |
| Provedores de modelos | Rubrica 2: um vetor `model_providers` a partir de um inventário de provedores e de evidências de benchmark de alternativas testadas (`swap-evidence`). |
| 4a | Memória de agente portável (`agent-memory.v1`): exportação, importação, quarentena e revisão no AgentForge, exportação no PrivateAIStack e pontuação na suíte. |
| 4b | Conectores de ferramentas MCP: aprovação por hash de definição, defesa contra "rug pulls" (definições de ferramentas trocadas silenciosamente), ferramentas do Forge servidas com regras de negação por padrão, e um `tool-inventory.v1` em que cada ferramenta declara seu backend (um backend exclusivo de fornecedor pontua 75 ou 100). |

## Início rápido

Gere um espaço de trabalho completo de saída de fornecedor, offline:

```bash
python scripts/create_vendor_exit_project.py my-ai-exit-check
cd my-ai-exit-check
python run.py
```

Usa dados fictícios e determinísticos, precisa apenas da biblioteca padrão do Python e não chama nenhuma API externa. Veja o [guia do Quickstart Kit](docs/quickstart-kit.md) (em inglês).

## Instalação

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

`ai-infrastructure-suite` fornece o instalador `ai-suite` e diagnósticos de compatibilidade. Cada projeto continua podendo ser instalado e usado de forma independente.

## O que não é

Linux of AI não é um modelo de fundação, nem um serviço de IA hospedado, nem uma certificação de conformidade, nem uma garantia legal. Não substitui a revisão humana em fluxos de alto risco nem prova que uma migração de modelo é automaticamente segura.

## Saiba mais (em inglês)

- [O ecossistema em resumo](README.md#ecosystem-at-a-glance): um cartão por pacote. As pontuações de capacidade são uma leitura qualitativa da documentação publicada, não um benchmark executado nem uma certificação de conformidade.
- [Missão](README.md#the-mission), [o problema](README.md#the-problem) e [arquitetura](README.md#architecture)
- O [guia Start Here](docs/start-here.md) e a [demo de saída de fornecedor](examples/vendor-exit-demo/)
- [Documentos de design](docs/)

## Segurança

Avisos de segurança publicados:

| Projeto | Aviso | Afetadas | Corrigido em |
|---|---|---|---|
| AgentForge | [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): credenciais podiam vazar em mensagens de exceção, tracebacks e logs | `agentforge-oss <= 0.5.5` | `0.5.6` |
| ModelSwapBench | [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): credenciais no `base_url` de um modelo eram gravadas em artefatos de execução e logs | `modelswapbench <= 0.1.0b4` | `0.1.0b5` |
| PrivateAIStack | [GHSA-mhfj-hqw5-84h5](https://github.com/sekacorn/PrivateAIStack/security/advisories/GHSA-mhfj-hqw5-84h5): configurações de URL aceitavam credenciais que podiam chegar aos logs INFO | `privateaistack <= 0.2.0b2` | `0.2.0b3` |

Para relatar uma vulnerabilidade, use **Report a vulnerability** na aba Security do repositório correspondente (relato privado de vulnerabilidades do GitHub), não uma issue pública. Veja [SECURITY.md](SECURITY.md).

## Licença

Todos os projetos do ecossistema Linux of AI usam a **Apache License 2.0**, a menos que um repositório declare explicitamente o contrário.
