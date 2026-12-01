# AgentOps Platform

[![CI](https://github.com/jagseeun/agentops-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/jagseeun/agentops-platform/actions/workflows/ci.yml)
[![Docker Image](https://github.com/jagseeun/agentops-platform/actions/workflows/docker-image.yml/badge.svg)](https://github.com/jagseeun/agentops-platform/actions/workflows/docker-image.yml)

AI Agent의 실행 요청을 안전하게 접수하고, 비동기 Worker로 처리하며, 실행 이력과 모델 호출을 추적하는 백엔드 플랫폼입니다.

처음에는 작은 FastAPI 프로젝트로 시작했지만 현재는 PostgreSQL, Redis, Celery, Alembic, CI/CD, Kubernetes, Observability를 연결해 운영 환경에 가까운 구조로 확장했습니다.

![AgentOps Platform architecture](docs/images/architecture.svg)

## 한눈에 보기

| 영역 | 구현 내용 |
| --- | --- |
| API | Workspace, Agent, Workflow, Run 관리 및 역할 기반 접근 제어 |
| 비동기 처리 | Redis Queue와 Celery Worker를 이용한 Run 처리 |
| 실행 안정성 | Run atomic claim, 상태 전이 검증, retry 제한, timeout 처리 |
| 데이터 | PostgreSQL, SQLAlchemy, Alembic migration, Neon DB 연결 |
| 추적 | RunEvent timeline, ModelCall 사용량, AuditLog, `X-Request-Id` |
| 관측성 | 구조화 JSON 로그, 실패 로그, Prometheus 요청 수·지연 시간 메트릭 |
| 테스트 | 운영 DB와 분리된 PostgreSQL 테스트 DB, 안전장치, 92개 테스트 |
| 배포 | Docker Compose, GHCR, Kubernetes manifest, GitHub Actions |

## Run 처리 흐름

1. FastAPI가 요청의 사용자 역할과 Workspace를 검증합니다.
2. Run을 PostgreSQL에 `queued` 상태로 저장하고 `run_id`를 Redis Queue에 전달합니다.
3. Celery Worker가 작업을 가져와 해당 Run을 원자적으로 claim합니다.
4. Run을 `running`으로 바꾸고 Workflow Step을 순서대로 실행합니다.
5. Model Gateway가 호출 결과, token, latency, cost, 오류를 `ModelCall`로 기록합니다.
6. 실행 과정은 `RunEvent`에 순서대로 쌓입니다.
7. 모든 Step이 끝나면 `completed`, 오류가 발생하면 `failed`로 저장합니다.

같은 작업이 중복 전달되더라도 `queued` 상태의 Run 하나만 claim할 수 있어 중복 처리를 방지합니다.

## 실행 화면

<table>
  <tr>
    <td width="50%"><strong>FastAPI Swagger</strong></td>
    <td width="50%"><strong>PostgreSQL 기반 전체 테스트</strong></td>
  </tr>
  <tr>
    <td><img src="docs/images/swagger-api.png" alt="FastAPI Swagger API documentation"></td>
    <td><img src="docs/images/pytest-results.png" alt="Pytest result showing 92 passed tests"></td>
  </tr>
</table>

## 실행 기록

한 번의 Run은 최종 상태만 남기는 것이 아니라, 시작·Step 실행·모델 호출·완료 또는 실패 과정을 timeline으로 보존합니다.

![Successful run timeline](docs/images/run-timeline.png)

- [성공한 Run JSON 예시](docs/examples/successful-run.json)
- [실패한 Run JSON 예시](docs/examples/failed-run.json)

실패 기록에는 원래 예외를 남기되 API key와 같은 민감 값은 저장 전에 마스킹합니다.

## 데이터 모델

모든 주요 리소스는 `workspace_id`를 기준으로 분리됩니다. Run은 Workflow에 속하고, 실행 과정은 RunEvent와 ModelCall로 연결됩니다.

![AgentOps Platform ERD](docs/images/erd.svg)

## 주요 기능

### Agent와 Workflow

- Workspace별 Agent 등록, 조회, 비활성화
- Agent 이름과 버전 조합의 중복 방지
- 여러 Workflow Step과 실행 순서 정의
- 다른 Workspace의 리소스 접근 차단

### Run과 Worker

- Run 생성과 상태 조회
- `queued → running → completed/failed` 상태 전이
- 실패한 Run retry와 최대 재시도 제한
- 원자적 claim을 통한 중복 실행 방지
- 오래 실행된 Run timeout 처리
- Run timeline 조회

### Model Gateway와 기록

- 모델 호출 횟수 제한
- prompt/completion token과 latency 기록
- 예상 비용과 성공·실패 상태 기록
- 민감 정보 마스킹
- Workspace별 모델 사용량 조회

### 운영 안전성

- 운영/개발 DB와 테스트 DB 분리
- `_test` DB 이름 검증과 동일 DB 사용 차단
- Alembic 기반 스키마 변경 이력
- liveness/readiness health check
- Request ID와 구조화 요청 로그
- Prometheus `/metrics/` endpoint

## 기술 스택

| 분류 | 기술 |
| --- | --- |
| Backend | Python 3.13, FastAPI, Pydantic |
| Database | PostgreSQL 16, Neon DB, SQLAlchemy, Alembic |
| Async Worker | Redis, Celery |
| Test | Pytest, FastAPI TestClient |
| Observability | Structured JSON Logging, Prometheus Client |
| Container | Docker, Docker Compose, GHCR |
| Deployment | Kubernetes, GitHub Actions |
| Package | uv |

## 주요 API

| Method | Path | 설명 |
| --- | --- | --- |
| `GET` | `/health/live` | API 프로세스 liveness 확인 |
| `GET` | `/health/ready` | DB 연결을 포함한 readiness 확인 |
| `GET` | `/metrics/` | Prometheus 메트릭 조회 |
| `POST` | `/workspaces` | Workspace 생성 |
| `POST` | `/agents` | Agent 생성 |
| `GET` | `/workspaces/{workspace_id}/agents` | Agent 목록 조회 |
| `POST` | `/workspaces/{workspace_id}/workflows` | Workflow 생성 |
| `POST` | `/workspaces/{workspace_id}/workflows/{workflow_id}/runs` | Run 생성 및 Queue 등록 |
| `GET` | `/workspaces/{workspace_id}/runs/{run_id}` | Run 상태 조회 |
| `POST` | `/workspaces/{workspace_id}/runs/{run_id}/retry` | 실패한 Run 재시도 |
| `GET` | `/workspaces/{workspace_id}/runs/{run_id}/timeline` | Run timeline 조회 |
| `GET` | `/workspaces/{workspace_id}/usage/model-calls` | 모델 호출 사용량 조회 |

전체 명세는 서버 실행 후 [Swagger UI](http://127.0.0.1:8000/docs)에서 확인할 수 있습니다.

## 로컬 실행

### 1. 환경 변수 준비

```powershell
Copy-Item .env.example .env
```

`.env`의 비밀번호와 연결 정보는 로컬 값으로 교체하며 실제 secret은 커밋하지 않습니다.

### 2. 서비스 실행

```powershell
docker compose up --build -d
docker compose ps
```

Compose는 다음 서비스를 함께 실행합니다.

- `api`: FastAPI 서버
- `worker`: Celery Worker
- `postgres`: PostgreSQL
- `redis`: Celery broker

### 3. Migration 적용

```powershell
docker compose exec api uv run alembic upgrade head
```

### 4. 상태 확인

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health/live
Invoke-RestMethod http://127.0.0.1:8000/health/ready
```

정상 응답:

```json
{"status":"ok"}
```

## 테스트

테스트 DB 준비와 전체 테스트 실행은 helper가 함께 처리합니다.

```powershell
uv run python tools/test.py -q
```

특정 테스트만 실행할 수도 있습니다.

```powershell
uv run python tools/test.py tests/runs/test_run_worker.py -q
```

테스트 DB가 꼬였을 때는 `_test`로 끝나는 DB만 삭제 후 재생성할 수 있습니다.

```powershell
uv run python tools/test.py --recreate-db -q
```

다음 조건에서는 테스트를 시작하지 않습니다.

- `TEST_DATABASE_URL`이 없음
- 테스트 DB 이름이 `_test`로 끝나지 않음
- `TEST_DATABASE_URL`과 `DATABASE_URL`이 같음

이 안전장치는 테스트가 개발 또는 운영 데이터를 비우는 사고를 막습니다.

## CI/CD와 배포

### GitHub Actions

- Pull Request와 `main` push에서 PostgreSQL 16 기반 전체 테스트 실행
- Docker image build 검증
- `main` image를 GHCR에 `latest`, `commit-sha` tag로 publish
- 수동 Kubernetes rollout workflow 제공

```text
ghcr.io/jagseeun/agentops-platform:latest
ghcr.io/jagseeun/agentops-platform:<commit-sha>
```

### Kubernetes

`deploy/kubernetes/`에 API, Worker, migration Job, ConfigMap, Secret 예시와 로컬 검증용 PostgreSQL/Redis manifest가 있습니다.

로컬 Docker Desktop Kubernetes에서 다음 항목을 검증했습니다.

- API, Worker, PostgreSQL, Redis Pod 실행
- liveness/readiness probe
- resource requests/limits
- migration Job
- LoadBalancer Service 접근
- Neon DB 연결과 Workspace write

```powershell
kubectl apply --dry-run=client -f deploy/kubernetes
```

운영 환경에서는 로컬 PostgreSQL/Redis 대신 Neon DB와 managed Redis 사용을 전제로 합니다.

## 프로젝트 구조

```text
agentops-platform/
├── app/
│   ├── api/              # FastAPI route와 dependency
│   ├── core/             # 설정, 보안, 메트릭, secret masking
│   ├── models/           # SQLAlchemy model
│   ├── repositories/     # DB 접근
│   ├── services/         # 비즈니스 규칙
│   ├── workers/          # Celery task와 Run Worker
│   └── providers/        # Model provider adapter
├── alembic/              # DB migration
├── deploy/kubernetes/    # Kubernetes manifest
├── docs/                 # 설계·배포 문서와 시각 자료
├── tests/                # API, Worker, 보안, DB 테스트
└── tools/                # 테스트 DB 및 smoke test helper
```

## 문서

- [PostgreSQL과 Alembic](docs/postgres-alembic.md)
- [CI/CD와 Kubernetes](docs/ci-cd.md)
- [성공한 Run 예시](docs/examples/successful-run.json)
- [실패한 Run 예시](docs/examples/failed-run.json)

이 프로젝트는 기능 수를 늘리는 것보다, Agent 실행 시스템을 **안전하게 실행하고 추적하며 배포할 수 있는 구조**로 만드는 데 집중합니다.
