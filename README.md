# 🐞 CIBug (Service Edition)

<p align="center">
  <b>설치형 PR 품질 게이트 및 AI 설명 서비스</b><br>
  <i>"내 코드만 검사한다, 내로남불 방지 CI 솔루션"</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white" alt="Python Version">
  <img src="https://img.shields.io/badge/Audit-PASS-green?style=flat-square" alt="Audit Status">
  <img src="https://img.shields.io/badge/Docker-Ready-blue?logo=docker&logoColor=white" alt="Docker Ready">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License">
</p>

---

## 📖 개요

**CIBug**는 Gitea 및 Drone CI 환경에 최적화된 **설치형 품질 게이트(Quality Gate)** 서비스입니다. 
단순히 전체 코드를 검사하는 것이 아니라, **PR에서 변경된 라인(Changed Lines)**에 대해서만 엄격한 린트 규칙과 AI 분석을 적용하여 개발자의 생산성을 높이고 코드 품질을 강제합니다.

## ✨ 핵심 기능

- **🌍 Polyglot 지원**: Python (`ruff`), JS/TS (`eslint`), Kotlin (`ktlint`) 어댑터 기본 내장.
- **🎯 결정론적 필터링**: 내가 수정한 코드의 문제만 지적합니다. 기존 기술 부채로 인한 노이즈를 완벽히 제거합니다.
- **🧠 AI Explainer (GLM-4)**: 단순 에러 메시지를 넘어, **ZhipuAI GLM-4** 엔진이 한국어로 친절한 수정 제안을 제공합니다.
- **🔌 Gitea 완전 통합**: Webhook을 통해 PR 생성 시 자동 스캔 후 Gitea 상태 창에 결과를 보고합니다.
- **🏗️ 분산 아키텍처**: FastAPI(API) + Redis(Queue) + Worker 구조로 대규모 프로젝트도 안정적으로 처리합니다.

## 🏗️ 시스템 아키텍처

```mermaid
graph TD
    User([개발자/CI]) -->|PR 생성| Gitea[Gitea Server]
    Gitea -->|Webhook| API[CIBug API Server]
    API -->|Job Enqueue| Redis[(Redis Queue)]
    Redis -->|Dequeue| Worker[CIBug Worker]
    Worker -->|Clone/Fetch| Repo[(Code Repo)]
    Worker -->|Run Engine| Engine{CIBug Engine}
    Engine -->|Scan| Linters[Ruff / ESLint / Ktlint]
    Engine -->|Diff Analysis| Filter[Lines Filter]
    Filter -->|Analyze| AI[GLM-4 AI Explainer]
    Worker -->|Save Result| DB[(PostgreSQL)]
    Worker -->|Report Status| Gitea
```

## 🚀 빠른 시작 (Docker & Colima)

macOS 사용자라면 **Colima**를 통해 가볍게 실행할 수 있습니다.

### 1. 환경 준비 (macOS)
```bash
brew install docker colima docker-compose
colima start
```

### 2. 서비스 실행
```bash
# 저장소 복제 후 이동
git clone https://github.com/your-org/cibug_aibot_gitea_mvp.git
cd cibug_aibot_gitea_mvp

# AI 키 설정 (선택 사항)
# docker-compose.yml 내 ZHIPUAI_API_KEY 주석 해제 후 입력

# 전체 스택 실행
docker-compose up --build -d
```

### 3. 접속 정보
- **🐙 Gitea**: [http://localhost:3000](http://localhost:3000) (초기 설치 후 계정 생성)
- **⚙️ CIBug API**: [http://localhost:8000/docs](http://localhost:8000/docs) (Swagger UI)

## 🛠️ 설정 가이드

### API Key 설정 (AI 설명 기능)
`docker-compose.yml` 파일의 환경 변수 섹션에 발급받은 키를 추가하세요.
```yaml
environment:
  ZHIPUAI_API_KEY: "your-zhipu-api-key-here"
```

### Gitea Webhook 등록
Gitea 레포지토리 설정 -> Webhooks에서 다음 주소를 추가하세요.
- **Target URL**: `http://api:8000/providers/gitea/webhook`
- **HTTP Method**: POST
- **Content Type**: application/json

## 📂 프로젝트 구조
- `apps/cibug_engine`: 핵심 분석 엔진 (Diff 파서, 스캐너 어댑터)
- `apps/cibug_service`: API 서버, 워커 로직, DB 모델
- `apps/cibug_runner`: CI 환경용 경량 CLI 도구

## 🔗 관련 문서
- [📝 상세 프로젝트 분석 리포트](AUDIT_REPORT.md)
- [🧪 테스트 플랜 및 결과](TEST_PLAN.md)
- [📈 개발 태스크 현황](.gemini/antigravity/brain/e7df3f6e-8823-41fe-9a37-91bd4fcb39d5/task.md)

## 📜 라이선스
Distributed under the **MIT License**. See `LICENSE` for more information.
