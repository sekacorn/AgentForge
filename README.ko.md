# Forge (AgentForge)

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

**비용 인식, 보안, 거버넌스를 기본으로 갖춘 오픈소스 멀티 에이전트 오케스트레이션 플랫폼.**

> 이 문서는 영어 [README](README.md)를 번역한 요약본이며, 내용은 영어판이 우선합니다. 마지막 동기화: 2026-12-21. 원어민의 번역 개선을 환영합니다.

Beta · Apache-2.0 · Python 3.11~3.13 · 최신 버전: [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/)

## 개요

Forge는 협업하는 여러 AI 에이전트를 구축하고 실행하고 최적화하고 통제하기 위한 플랫폼입니다. 슈퍼바이저가 목표를 나누어 병렬 워커에게 맡기고, 비용을 추적하고, 도구를 제한하며, 검증 가능한 감사 기록을 남깁니다. PyPI 패키지 이름은 `agentforge-oss`, 임포트 이름은 `forge`입니다. 결정론적인 오프라인 제공자 덕분에 API 키 없이 바로 실행됩니다.

이 프로젝트는 [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) 생태계의 일부이며 단독으로도 사용할 수 있습니다. Linux of AI는 독립 오픈소스 프로젝트로, Linux Foundation과 제휴, 보증, 후원 관계가 없습니다.

## 기능

- 멀티 에이전트 오케스트레이션(슈퍼바이저 + 병렬 워커)과 지능형 모델 라우팅(`cost_optimized`, `quality_first`, `balanced`, `fixed`)
- 제공자: Anthropic, OpenAI, Amazon Bedrock, Ollama(명시적 활성화), OpenAI 호환 엔드포인트, 오프라인 결정론적 제공자
- 실행 전 예산 확인과 단계별 예산 한도, 실행·모델·에이전트별 토큰 및 비용 집계
- 도구 샌드박스(허용/거부 목록, 타임아웃, 위험한 도구는 기본 거부), RBAC, 프롬프트 인젝션 휴리스틱, PII 마스킹
- SHA-256 해시 체인 기반의 변조 감지 감사 로그(`forge audit`)와 Policy as Code 거버넌스
- 이식 가능한 메모리(`agent-memory.v1`): 내보내기, 가져오기, 격리, 검토
- MCP 도구 커넥터(`[mcp]` 추가 기능): 정의 해시 기반 승인, 러그풀 방어, 기본 거부 방식의 도구 제공, `forge tools inventory`

## 설치

```bash
pip install agentforge-oss
pip install "agentforge-oss[anthropic,openai]"
pip install "agentforge-oss[mcp]"
```

## 빠른 시작

```bash
forge run "Plan a product launch and calculate 15% of 3,400" --verbose
forge models
forge audit
forge memory export ./memory-export
forge mcp status
```

## 한계

- 호스팅 제공자(Anthropic, OpenAI, Bedrock, OpenAI 호환)는 CI에서 각 제공자 형태를 흉내 낸 오프라인 가짜 구현(provider-shaped offline fakes)으로 검증하며, 실제 벤더 계정으로는 검증하지 않습니다.
- Forge는 애플리케이션 수준의 통제를 제공하지만, 신뢰할 수 없는 코드를 실행할 때 OS 수준의 격리를 대신하지 않습니다. 그런 도구는 컨테이너나 microVM에서 실행하세요.
- 여러 프로세스가 하나의 감사 파일을 공유할 때 쓰기 조정은 운영자의 책임입니다.
- Beta 단계이므로 1.0 이전에 API가 바뀔 수 있습니다.

## 보안

| 권고 | 영향받는 버전 | 수정 버전 |
|---|---|---|
| [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): 제공자 오류와 요청 URL을 통해 자격 증명이 예외 메시지, 트레이스백, 로그로 유출될 수 있음 | `<= 0.5.5` | `0.5.6` |

취약점은 Security 탭의 **Report a vulnerability**(GitHub 비공개 취약점 보고)로 알려 주세요. 공개 issue는 사용하지 마세요. 자세한 내용은 [SECURITY.md](SECURITY.md)를 참고하세요.

## 전체 문서 (영어)

명령어, 설정, API, 전체 한계 목록은 영어 [README](README.md)를 참고하세요.

## 라이선스

[Apache License 2.0](LICENSE)을 따릅니다.
