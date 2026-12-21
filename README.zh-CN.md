<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.svg">
    <img src="assets/brand/logo-light.svg" alt="Linux of AI" width="360">
  </picture>
</h1>

<p align="center">
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <strong>免费、开放、可移植的 AI 基础设施。</strong><br>
  让离开任何 AI 供应商变得低成本且可证明。
</p>

> 本文是英文 [README](README.md) 的翻译摘要，内容以英文版为准。最后同步：2026-12-21。欢迎母语使用者改进译文。

> **独立项目。** Linux of AI 是独立的开源项目，与 Linux 基金会（Linux Foundation）没有任何隶属、认可或赞助关系。"Linux of AI" 只是一个描述性名称，指一个开放、可移植的 AI 基础设施生态。它不是操作系统，也不是内核。

## 概述

供应商是系统**运行**的地方；你的 Git 仓库是系统**定义**的地方。Linux of AI 由八个可独立使用的 Python 软件包组成，帮助团队构建可检查、受治理、可度量、可替换、不被单一供应商锁定的 AI 系统。

### 软件包

| 项目 | 软件包（PyPI 最新版本） | 作用 |
|---|---|---|
| [AgentForge](https://github.com/sekacorn/AgentForge) | [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/) | 多智能体编排：模型路由、预算控制、沙箱工具、可移植记忆、MCP 连接器 |
| [AgentPolicyPack](https://github.com/sekacorn/AgentPolicyPack) | [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/) | 面向智能体操作的确定性、默认拒绝（fail-closed）的策略即代码 |
| [AIAuditLog](https://github.com/sekacorn/AIAuditLog) | [![aiauditlog](https://img.shields.io/pypi/v/aiauditlog.svg?label=aiauditlog)](https://pypi.org/project/aiauditlog/) | 防篡改审计事件（RFC 8785 规范化 JSON，SHA-256 哈希链） |
| [AIMeter](https://github.com/sekacorn/AIMeter) | [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/) | 用量、成本，以及每次成功结果的成本 |
| [ModelSwapBench](https://github.com/sekacorn/ModelSwapBench) | [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/) | 模型替换基准测试与供应商退出报告 |
| [OpenOntologyLite](https://github.com/sekacorn/OpenOntologyLite) | [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/) | 可移植的业务语义，提供 JSON-LD 导出（OpenOntologyLite envelope） |
| [PrivateAIStack](https://github.com/sekacorn/PrivateAIStack) | [![privateaistack](https://img.shields.io/pypi/v/privateaistack.svg?label=privateaistack)](https://pypi.org/project/privateaistack/) | 本地优先部署：Ollama、PostgreSQL RAG、受治理的代码审查 |
| [AI Infrastructure Suite](https://github.com/sekacorn/AI-Infrastructure-Suite) | [![ai-infrastructure-suite](https://img.shields.io/pypi/v/ai-infrastructure-suite.svg?label=ai-infrastructure-suite)](https://pypi.org/project/ai-infrastructure-suite/) | 统一安装器、诊断工具和供应商退出报告 |

所有软件包均为 Beta 版，采用 Apache-2.0 许可证，默认离线运行，支持 Python 3.11 至 3.13。

### 供应商退出报告：12 个维度

`ai-suite exit-report` 从 12 个维度评估离开某个供应商的难度，每个维度从 0（最易迁移）到 100（锁定最深，或没有证据）：

策略 `policies` · 提示词 `prompts` · 嵌入向量 `embeddings` · 微调 `fine_tunes` · 记忆 `memory` · 审计历史 `audit_history` · 成本历史 `cost_history` · 工具连接器 `tool_connectors` · 身份 `identities` · 本体 `ontology` · 合同条款 `contract_terms` · 模型提供商 `model_providers`

报告的每一行都会说明哪些检查由扫描器亲自重新执行，哪些声明仍只是运营方的证明（attested）。该套件从不运行模型。恢复结果是针对确定性的离线模拟配置验证的，并非真实的供应商恢复；合同条款始终为 attested；仅有证明（attested）的证据永远不会得到 0 分。详见[退出报告文档](https://github.com/sekacorn/AI-Infrastructure-Suite/blob/main/docs/exit-report.md)（英文）。

### 各阶段交付内容

| 阶段 | 交付内容 |
|---|---|
| 0 | 按 12 个维度对每个软件包做锁定审计，并提供供应商退出快速入门。 |
| 1 | `ai-suite exit-report`：离线证据报告，带有版本化的 schema 和与摘要（digest）绑定的声明。 |
| 2 | [三配置恢复演示](examples/restore-demo/)：内容、行为和重新导出三道检查，针对模拟各提供商接口形态的离线假实现（provider-shaped offline fakes）进行验证，包括链式迁移。这不是真实的供应商恢复。 |
| 3a | 嵌入锁定检测（`embedding-portability.v1`），依据保留的源文本和向量摘要评分。 |
| 3b | 使用内置模型重新嵌入，以**邻域一致性**（neighborhood agreement，而非搜索质量）对照运营方声明的阈值进行比较。 |
| 模型提供商 | 评分规则 2：新增 `model_providers` 维度，依据提供商清单和已测试替代方案的基准证据（`swap-evidence`）。 |
| 4a | 可移植的智能体记忆（`agent-memory.v1`）：在 AgentForge 中导出、导入、隔离和审核，在 PrivateAIStack 中导出，在套件中评分。 |
| 4b | MCP 工具连接器：按定义哈希审批、防御 "rug-pull"（工具定义被暗中替换）、在默认拒绝规则下对外提供 Forge 工具，以及 `tool-inventory.v1`，其中每个工具都必须声明其后端（仅限供应商的后端得分为 75 或 100）。 |

## 快速开始

生成一个完整的离线供应商退出工作区：

```bash
python scripts/create_vendor_exit_project.py my-ai-exit-check
cd my-ai-exit-check
python run.py
```

它使用确定性的虚构示例数据，只需要 Python 标准库，不调用任何外部 API。详见 [Quickstart Kit 指南](docs/quickstart-kit.md)（英文）。

## 安装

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

`ai-infrastructure-suite` 提供 `ai-suite` 安装器和兼容性诊断；各项目仍可独立安装和使用。

## 这不是什么

Linux of AI 不是：基础模型；托管的 AI 服务；合规认证；法律保证；高风险工作流中人工审查的替代品；任何模型迁移自动安全的证明。

## 了解更多（英文）

- [生态一览](README.md#ecosystem-at-a-glance)：每个软件包一张卡片。能力评分是基于公开文档的定性解读，不是基准测试结果，也不是合规认证。
- [使命](README.md#the-mission)、[要解决的问题](README.md#the-problem)和[架构](README.md#architecture)
- [入门指南](docs/start-here.md)和[供应商退出演示](examples/vendor-exit-demo/)
- [设计文档](docs/)

## 安全

已发布的安全公告：

| 项目 | 公告 | 受影响版本 | 修复版本 |
|---|---|---|---|
| AgentForge | [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5)：凭据可能泄露到异常信息、回溯和日志中 | `agentforge-oss <= 0.5.5` | `0.5.6` |
| ModelSwapBench | [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5)：模型 `base_url` 中的凭据被写入运行产物和日志 | `modelswapbench <= 0.1.0b4` | `0.1.0b5` |
| PrivateAIStack | [GHSA-mhfj-hqw5-84h5](https://github.com/sekacorn/PrivateAIStack/security/advisories/GHSA-mhfj-hqw5-84h5)：URL 配置接受凭据，可能出现在 INFO 日志中 | `privateaistack <= 0.2.0b2` | `0.2.0b3` |

报告漏洞：请在对应仓库的 Security 标签页使用 **Report a vulnerability**（GitHub 私密漏洞报告），不要提交公开 issue。详见 [SECURITY.md](SECURITY.md)。

## 许可证

Linux of AI 生态中的所有项目均采用 **Apache License 2.0**，除非某个仓库另有明确说明。
