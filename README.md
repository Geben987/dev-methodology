# 통합 개발 방법론 v2.0

**Universal Dev Methodology** — 어떤 프로젝트에도 재사용 가능한 범용 구조

---

## 📐 8 PHASE 전체 구조

| Phase | 내용 | 시간 | 산출물 |
|-------|------|------|--------|
| **1** | 목표 정의 & 문제 구조화 (Goals / Non-goals 합의) | ~2일 | `tech_spec.md` |
| **2** | 요구사항 분석 & 기능 분해 (마일스톤으로 분할) | ~3시간 | `plan.md` |
| **3** | 시스템 아키텍처 설계 (데이터 흐름 / API / ERD) | ~1일 | `architecture.md` |
| **4** | 개발 환경 & 인프라 세팅 (Docker / .env / Makefile) | ~2시간 | `docker-compose.yml` |
| **5** | 모듈 단위 개발 (Agent TDD) - "go" → 테스트 → 구현 → 커밋 | 세션 단위 | `plan.md [x] 누적` |
| **6** | 테스트 & 검증 (증거 없으면 완료 아님) | Phase당 1회 | `VERIFICATION.md` |
| **7** | 배포 & 운영 (무료 우선 4단계 에스컬레이션) | ~1시간 | Live URL |
| **8** | 유지보수 & 자동화 고도화 (실패 → 기록 → 다음 세션 반영) | 상시 | `LessonsLearned.md` |

---

## 🤖 모델별 역할 분배

| 역할 | 모델 | 설명 |
|------|------|------|
| **ANCHOR** | GPT-4o | Tech Spec 기준 문서 작성. 종합 분석력. Python 표준 패턴. |
| **REVIEWER** | Gemini Pro | 비판적 교차 검증. 핵심을 짧고 날카롭게. Phase 5 피드백. |
| **MAIN CODER** | Claude Sonnet | Phase 5 구현 메인. 긴 코드 강점. 최신 Python. 컨텍스트 판단. |
| **MEDIATOR** | PAL MCP | 모델 간 충돌 자동 중재. 최대 30라운드 토론. consensus 도구. |
| **DEEP REVIEWER** | DeepThink | Phase 1 심층 검증. 다른 모델이 놓치는 논리 결함 발견. |

---

## 💻 GSD 핵심 명령어

| 명령어 | 용도 | 언제 쓰나 |
|--------|------|----------|
| `/gsd:new-project` | 새 프로젝트 초기화 (리서치→요구사항→로드맵) | 프로젝트 처음 시작 |
| `/gsd:plan-phase [N]` | Phase N 실행 계획 생성 | 새 Phase 시작 전 |
| `/gsd:execute-phase` | Phase 계획 실행 (코드+테스트+커밋) | PLAN.md 승인 후 |
| `/gsd:quick` | 소규모 수정/문서 업데이트 (1-2파일) | 간단한 fix, 수식 수정 |
| `/gsd:debug` | 버그 조사+수정 (과학적 방법) | 버그 발견 시 |
| `/gsd:review` | 크로스-AI 코드 리뷰 | Phase 완료 후 |
| `/gsd:verify-work` | Phase 목표 달성 검증 | Phase 실행 완료 후 |
| `/gsd:ui-phase` | UI 스펙 생성→검증→실행 | 프론트엔드 Phase |
| `/gsd:next` | 다음 태스크 자동 진행 | 세션 중 이어서 |
| `/gsd:progress` | 현재 상태 확인 | 새 세션 복귀 시 |

---

## 🔄 PHASE 5 — TDD 구현 루프 (핵심)

```
📝 테스트 먼저 (RED)
  ↓
⚡ "go" 입력 (최소 코드 구현)
  ↓
✅ 테스트 통과 (GREEN — pytest 0 failed)
  ↓
🤖 PAL MCP 리뷰 (Gemini precommit 검증)
  ↓
💾 커밋 (feat: [마일스톤명])
  ↓
📋 plan.md [x] 업데이트 (다음 항목으로)
```

---

## ⚙️ 실행 명령어

### 설치
```bash
uv sync                    # 의존성 설치
# 또는
pip install -e ".[dev]"
```

### 서버 실행
```bash
uvicorn src.main:app --reload    # FastAPI 서버
docker-compose up -d             # 인프라 (Temporal, Redis)
```

### 테스트
```bash
pytest tests/ -v --cov=src --cov-report=term-missing
ruff check . && ruff format .    # 린터
mypy src/                        # 타입 체크
npx playwright test              # E2E
```

### 배포
```bash
# 1순위: Netlify (프론트엔드)
netlify deploy --build --prod

# 2순위: GitHub Pages (정적)
npm run build && npx gh-pages -d dist

# 세션 종료 전 자동 백업
git add . && git commit -m "chore: session checkpoint" && git push
```

---

## 📦 핵심 산출물

| 파일 | 설명 |
|------|------|
| **tech_spec.md** | Goals, Non-goals, Requirements, Architecture. 6인 합의 후 확정. 모든 구현의 기준. |
| **plan.md** | 마일스톤 + sub-task [ ]/[x] 체크리스트. 진행 추적. 세션 인수인계 메모. |
| **CLAUDE.md** | AI 행동 규칙. 세션 시작 시 자동 로드. TDD, 100줄 제한, 테스트 먼저 강제. |
| **LessonsLearned.md** | 오류→해결 누적 오답노트. 다음 세션에서 동일 실수 방지. 7개 이상 교훈 수록. |

---

## 🔁 세션 이어가기

| 상황 | 현재 창 | 새 창에서 |
|------|--------|----------|
| 일반 작업 | `/save-session` | `/resume-session` |
| GSD 작업 | 그냥 닫아도 됨 | `/gsd:next` 또는 `/gsd:progress` |
| 컨텍스트 80%+ | Ctrl+C로 중단 | `/gsd:progress` → 현황 확인 후 이어서 |
| 다음날 복귀 | — | `/gsd:progress` → plan.md 확인 |

---

## 🚀 배포 무료 한도 (4단계 에스컬레이션)

| 순위 | 플랫폼 | 용도 | 핵심 한도 | 자동? |
|------|--------|------|----------|-------|
| **1순위** | Netlify | SPA / 프론트엔드 | 300분/월 빌드, 100GB 대역폭 | ✅ 자동 |
| **2순위** | GitHub Pages | 정적 HTML/CSS/JS | 100GB/월 | ✅ 자동 |
| **3순위** | ngrok | 로컬 API 외부 노출 | 1터널, 8시간 | ⚠️ 확인 후 |
| **4순위** | Railway/Render | 항상 켜진 서버 | 500시간/월 | ⚠️ 확인 후 |

---

**Universal Dev Methodology v2.0** — GPT-4o × Gemini Pro 교차검증 | 2026-04-07
