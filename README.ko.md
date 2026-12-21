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
  <strong>한국어</strong> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <strong>무료이고 개방적이며 이식 가능한 AI 인프라.</strong><br>
  어떤 AI 벤더든 적은 비용으로, 증명 가능한 방식으로 떠날 수 있도록.
</p>

> 이 문서는 영어 [README](README.md)를 번역한 요약본이며, 내용은 영어판이 우선합니다. 마지막 동기화: 2026-12-21. 원어민의 번역 개선을 환영합니다.

> **독립 프로젝트입니다.** Linux of AI는 독립적인 오픈소스 프로젝트이며 Linux Foundation과 제휴, 보증, 후원 관계가 전혀 없습니다. "Linux of AI"는 개방적이고 이식 가능한 AI 인프라 생태계를 가리키는 설명적인 이름일 뿐이며, 운영체제나 커널이 아닙니다.

## 개요

벤더는 시스템이 **실행되는** 곳이고, 여러분의 Git 저장소는 시스템이 **정의되는** 곳입니다. Linux of AI는 각각 독립적으로 쓸 수 있는 8개의 Python 패키지로 구성되며, 검사 가능하고, 거버넌스가 적용되고, 측정 가능하고, 교체 가능하며, 단일 벤더에 갇히지 않는 AI 시스템을 만들도록 돕습니다.

### 패키지

| 프로젝트 | 패키지 (PyPI 최신 버전) | 역할 |
|---|---|---|
| [AgentForge](https://github.com/sekacorn/AgentForge) | [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/) | 멀티 에이전트 오케스트레이션: 모델 라우팅, 예산 관리, 샌드박스 도구, 이식 가능한 메모리, MCP 커넥터 |
| [AgentPolicyPack](https://github.com/sekacorn/AgentPolicyPack) | [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/) | 에이전트 동작을 위한 결정론적, 기본 거부(fail-closed) 방식의 Policy as Code |
| [AIAuditLog](https://github.com/sekacorn/AIAuditLog) | [![aiauditlog](https://img.shields.io/pypi/v/aiauditlog.svg?label=aiauditlog)](https://pypi.org/project/aiauditlog/) | 변조 감지가 가능한 감사 이벤트 (RFC 8785 정규화 JSON, SHA-256 체인) |
| [AIMeter](https://github.com/sekacorn/AIMeter) | [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/) | 사용량, 비용, 성공한 결과당 비용 |
| [ModelSwapBench](https://github.com/sekacorn/ModelSwapBench) | [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/) | 모델 교체 벤치마크와 벤더 이탈 보고서 |
| [OpenOntologyLite](https://github.com/sekacorn/OpenOntologyLite) | [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/) | 이식 가능한 비즈니스 의미 정의, JSON-LD 내보내기 (OpenOntologyLite envelope) 지원 |
| [PrivateAIStack](https://github.com/sekacorn/PrivateAIStack) | [![privateaistack](https://img.shields.io/pypi/v/privateaistack.svg?label=privateaistack)](https://pypi.org/project/privateaistack/) | 로컬 우선 배포: Ollama, PostgreSQL RAG, 거버넌스가 적용된 코드 리뷰 |
| [AI Infrastructure Suite](https://github.com/sekacorn/AI-Infrastructure-Suite) | [![ai-infrastructure-suite](https://img.shields.io/pypi/v/ai-infrastructure-suite.svg?label=ai-infrastructure-suite)](https://pypi.org/project/ai-infrastructure-suite/) | 통합 설치 도구, 진단, 벤더 이탈 보고서 |

모든 패키지는 Beta 단계이며 Apache-2.0 라이선스를 따르고, 기본적으로 오프라인으로 동작하며, Python 3.11~3.13을 지원합니다.

### 벤더 이탈 보고서: 12개 벡터

`ai-suite exit-report`는 벤더를 떠나기가 얼마나 어려운지를 12개 벡터로 평가합니다. 각 벡터는 0(가장 이식성 높음)부터 100(가장 강하게 종속됨, 또는 증거 없음)까지입니다.

정책 `policies` · 프롬프트 `prompts` · 임베딩 `embeddings` · 파인튜닝 `fine_tunes` · 메모리 `memory` · 감사 이력 `audit_history` · 비용 이력 `cost_history` · 도구 커넥터 `tool_connectors` · ID `identities` · 온톨로지 `ontology` · 계약 조건 `contract_terms` · 모델 제공자 `model_providers`

보고서의 각 행은 스캐너가 직접 다시 실행한 검사와, 운영자의 진술(attested)로만 남는 주장을 구분해 표시합니다. 스위트는 모델을 실행하지 않습니다. 복원은 결정론적인 오프라인 모의 프로필로 검증하며 실제 벤더 복원이 아닙니다. 계약 조건은 항상 attested이고, attested 증거만으로는 절대 0점이 되지 않습니다. 자세한 내용은 [이탈 보고서 문서](https://github.com/sekacorn/AI-Infrastructure-Suite/blob/main/docs/exit-report.md)(영어)를 참고하세요.

### 단계별 결과물

| 단계 | 결과물 |
|---|---|
| 0 | 모든 패키지를 12개 벡터로 종속성 감사하고, 벤더 이탈 퀵스타트를 제공. |
| 1 | `ai-suite exit-report`: 버전이 지정된 스키마와 다이제스트에 묶인 주장을 갖춘 오프라인 증거 보고서. |
| 2 | [3개 프로필 복원 데모](examples/restore-demo/): 내용, 동작, 재내보내기의 세 관문을 각 제공자 형태를 흉내 낸 오프라인 가짜 구현(provider-shaped offline fakes)으로 검증하며, 연쇄 마이그레이션을 포함. 실제 벤더 복원은 아닙니다. |
| 3a | 임베딩 종속성 탐지 (`embedding-portability.v1`): 보존된 원본 텍스트와 벡터 다이제스트로 평가. |
| 3b | 내장 모델을 이용한 재임베딩. 운영자가 선언한 임계값에 대해 **이웃 일치도**(neighborhood agreement, 검색 품질이 아님)로 비교. |
| 모델 제공자 | 평가 기준 2: 제공자 목록과 테스트된 대안의 벤치마크 증거(`swap-evidence`)에 기반한 `model_providers` 벡터. |
| 4a | 이식 가능한 에이전트 메모리 (`agent-memory.v1`): AgentForge에서 내보내기, 가져오기, 격리, 검토, PrivateAIStack에서 내보내기, 스위트에서 평가. |
| 4b | MCP 도구 커넥터: 정의 해시 기반 승인, 러그풀(도구 정의 바꿔치기) 방어, 기본 거부 규칙하에서 Forge 도구 제공, 그리고 모든 도구가 백엔드를 선언하는 `tool-inventory.v1` (벤더 전용 백엔드는 75 또는 100점). |

## 빠른 시작

완전히 오프라인으로 동작하는 벤더 이탈 작업 공간을 생성합니다.

```bash
python scripts/create_vendor_exit_project.py my-ai-exit-check
cd my-ai-exit-check
python run.py
```

결정론적인 가상 데이터를 사용하고, Python 표준 라이브러리만 필요하며, 외부 API를 호출하지 않습니다. 자세한 내용은 [Quickstart Kit 가이드](docs/quickstart-kit.md)(영어)를 참고하세요.

## 설치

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

`ai-infrastructure-suite`는 `ai-suite` 설치 도구와 호환성 진단을 제공합니다. 각 프로젝트는 계속 독립적으로 설치하고 사용할 수 있습니다.

## 이것이 아닌 것

Linux of AI는 파운데이션 모델, 호스팅형 AI 서비스, 규정 준수 인증, 법적 보증이 아닙니다. 고위험 워크플로에서 사람의 검토를 대신하지 않으며, 모델 마이그레이션이 자동으로 안전하다는 증명도 아닙니다.

## 더 알아보기 (영어)

- [생태계 한눈에 보기](README.md#ecosystem-at-a-glance): 패키지별 카드. 기능 점수는 공개 문서를 바탕으로 한 정성적 평가이며, 벤치마크 실행 결과나 규정 준수 인증이 아닙니다.
- [미션](README.md#the-mission), [해결하려는 문제](README.md#the-problem), [아키텍처](README.md#architecture)
- [Start Here 가이드](docs/start-here.md)와 [벤더 이탈 데모](examples/vendor-exit-demo/)
- [설계 문서](docs/)

## 보안

공개된 보안 권고:

| 프로젝트 | 권고 | 영향받는 버전 | 수정 버전 |
|---|---|---|---|
| AgentForge | [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): 자격 증명이 예외 메시지, 트레이스백, 로그로 유출될 수 있음 | `agentforge-oss <= 0.5.5` | `0.5.6` |
| ModelSwapBench | [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): 모델 `base_url`의 자격 증명이 실행 산출물과 로그에 기록됨 | `modelswapbench <= 0.1.0b4` | `0.1.0b5` |
| PrivateAIStack | [GHSA-mhfj-hqw5-84h5](https://github.com/sekacorn/PrivateAIStack/security/advisories/GHSA-mhfj-hqw5-84h5): URL 설정이 자격 증명을 허용하여 INFO 로그에 남을 수 있음 | `privateaistack <= 0.2.0b2` | `0.2.0b3` |

취약점은 해당 저장소 Security 탭의 **Report a vulnerability**(GitHub 비공개 취약점 보고)로 알려 주세요. 공개 issue는 사용하지 마세요. 자세한 내용은 [SECURITY.md](SECURITY.md)를 참고하세요.

## 라이선스

Linux of AI 생태계의 모든 프로젝트는 저장소에 별도로 명시하지 않는 한 **Apache License 2.0**을 따릅니다.
