---
description: "Task list for Sistema de Recepção e Triagem Inteligente — UPA/UBS"
---

# Tasks: Sistema de Recepção e Triagem Inteligente — UPA/UBS

**Input**: Design documents from `specs/001-recepcao-triagem/`

**Prerequisites**: plan.md ✅ | spec.md ✅ | research.md ✅ | data-model.md ✅ | contracts/api.md ✅

**Stack**: Python 3.12 + FastAPI + PostgreSQL 16 (backend) · React 18 + TypeScript + Vite (frontend)

## Format: `[ID] [P?] [Story?] Description`

- **[P]**: Can run in parallel (different files, no shared dependencies at this stage)
- **[Story]**: US1–US4 maps to user stories from spec.md

---

## Phase 1: Setup

**Purpose**: Estrutura de projeto e configuração inicial do ambiente de desenvolvimento.

- [ ] T001 Create `backend/` and `frontend/` directories at repository root per plan.md structure
- [ ] T002 [P] Initialize Python 3.12 project in `backend/pyproject.toml` with all dependencies: FastAPI 0.115, SQLAlchemy 2.x, alembic, pydantic-settings, anthropic, python-jose[cryptography], passlib[bcrypt], pytest, pytest-asyncio, httpx
- [ ] T003 [P] Initialize React 18 + TypeScript + Vite project in `frontend/` with: TanStack Query 5, Zustand 4, Tailwind CSS 3, axios, react-router-dom 6, vitest, @testing-library/react
- [ ] T004 [P] Configure ruff + mypy in `backend/pyproject.toml` and add `.pre-commit-config.yaml` at repo root
- [ ] T005 [P] Configure ESLint + Prettier in `frontend/package.json` and Tailwind CSS in `frontend/tailwind.config.ts` + `frontend/src/index.css`
- [ ] T006 Create `backend/.env.example` documenting: `DATABASE_URL`, `ANTHROPIC_API_KEY`, `SECRET_KEY`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `REFRESH_TOKEN_EXPIRE_HOURS`
- [ ] T007 [P] Create `frontend/.env.example` documenting: `VITE_API_URL=http://localhost:8000/api/v1`, `VITE_WS_URL=ws://localhost:8000`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Infraestrutura compartilhada que DEVE estar completa antes de qualquer user story.

**⚠️ CRÍTICO**: Nenhuma user story pode começar até esta fase estar completa.

- [ ] T008 Configure PostgreSQL 16 database connection and initialize Alembic in `backend/alembic/` with async target_metadata pointing to `backend/src/models/`
- [ ] T009 [P] Implement `backend/src/core/config.py` using pydantic-settings — load all env vars, expose typed `Settings` singleton
- [ ] T010 [P] Implement `backend/src/core/database.py` — async SQLAlchemy engine, `AsyncSession` factory, `get_db` FastAPI dependency
- [ ] T011 [P] Implement `backend/src/core/security.py` — JWT create/decode (python-jose), bcrypt hash/verify (passlib), `get_current_user` dependency, `require_role(roles)` dependency factory
- [ ] T012 Create `User` SQLAlchemy model in `backend/src/models/user.py` — fields: `id UUID PK`, `username VARCHAR(50) UNIQUE`, `full_name VARCHAR(200)`, `role ENUM(RECEPTIONIST,MEDICAL,ADMIN)`, `password_hash`, `is_active BOOL`, `created_at TIMESTAMPTZ`
- [ ] T013 Generate Alembic migration for `users` table in `backend/alembic/versions/` and verify `alembic upgrade head` succeeds
- [ ] T014 Implement auth router in `backend/src/api/v1/auth.py` — `POST /auth/login` (validate credentials, return JWT + user profile), `GET /auth/me` (return current user from token)
- [ ] T015 Create `backend/scripts/seed_admin.py` — create admin user from `ADMIN_USERNAME`/`ADMIN_PASSWORD` env vars; idempotent (skip if already exists)
- [ ] T016 Implement `backend/src/main.py` — FastAPI app factory, register all v1 routers under `/api/v1`, configure CORS for frontend origin, lifespan context for DB engine
- [ ] T017 [P] Implement `ConnectionManager` class in `backend/src/api/v1/ws.py` — `connect`, `disconnect`, `broadcast_queue`, `broadcast_panel` async methods; separate sets for queue and panel connections

**Checkpoint**: `uvicorn src.main:app --reload` roda sem erros; `POST /api/v1/auth/login` retorna JWT.

---

## Phase 3: User Story 1 — Registro e Triagem (Priority: P1) 🎯 MVP

**Goal**: Registrar paciente, obter recomendação de prioridade Manchester via IA, gerar ficha numerada.

**Independent Test**: `POST /api/v1/registrations` com queixa de fratura de fêmur + hipotensão retorna `priority=1 (Vermelho)`, `alarm_signs` contém "hipotensão" e "taquicardia", `ticket_number` único é gerado.

### Backend — Models

- [ ] T018 [P] [US1] Create `Patient` SQLAlchemy model in `backend/src/models/patient.py` — `id UUID PK`, `full_name`, `birth_date DATE nullable`, `estimated_age SMALLINT nullable`, `sex ENUM(M,F,NI)`, `created_at`; CHECK constraint: exactly one of birth_date or estimated_age
- [ ] T019 [P] [US1] Create `TriageTicket` SQLAlchemy model in `backend/src/models/ticket.py` — all fields from data-model.md: `ticket_number`, `patient_id FK`, `chief_complaint`, `vital_signs JSONB`, `detected_alarm_signs JSONB`, `ai_recommended_priority SMALLINT`, `ai_justification`, `final_priority SMALLINT`, `override_reason nullable`, `overridden_by FK nullable`, `status ENUM(WAITING,IN_SERVICE,ATTENDED,VOLUNTARY_EXIT)`, `registered_by FK`, `created_at`, `status_updated_at`
- [ ] T020 [P] [US1] Create `AuditLog` SQLAlchemy model in `backend/src/models/audit_log.py` — `id UUID PK`, `entity_type`, `entity_id UUID`, `event_type`, `old_value JSONB nullable`, `new_value JSONB`, `performed_by FK → User`, `performed_at TIMESTAMPTZ`; no UPDATE/DELETE allowed (enforced in service layer)
- [ ] T021 [US1] Generate Alembic migration for `patients`, `triage_tickets`, `audit_logs` tables in `backend/alembic/versions/`; add indexes per data-model.md (status+priority+created_at composite, patient_id, entity_type+entity_id+performed_at)

### Backend — Services

- [ ] T022 [P] [US1] Implement `TriageClassifier` abstract base class and `TriageResult` dataclass in `backend/src/services/triage/classifier.py` — `classify(patient_data: dict) -> TriageResult`; `TriageResult` has: `priority: int`, `alarm_signs: list[str]`, `justification: str`, `confidence: str`
- [ ] T023 [US1] Implement `ClaudeTriageClassifier` in `backend/src/services/triage/claude_classifier.py` — system prompt with Manchester protocol levels + 40 few-shot cases from `backend/data/manchester_cases.json`; call `claude-haiku-4-5`, request structured JSON output; circuit breaker: on API error return `TriageResult(priority=2, alarm_signs=[], justification="Classificação manual obrigatória — agente indisponível", confidence="LOW")`
- [ ] T024 [P] [US1] Create `backend/data/manchester_cases.json` with the 40 reference clinical cases from the spec (cases provided by user, already defined in spec context)
- [ ] T025 [P] [US1] Implement `AuditService` in `backend/src/services/audit_service.py` — `log_event(session, entity_type, entity_id, event_type, old_value, new_value, performed_by_id)` method; writes to `audit_logs` table; never raises (log errors internally)
- [ ] T026 [US1] Implement `RegistrationService` in `backend/src/services/registration_service.py` — `create_registration(session, data, classifier, audit_service, current_user)`: (1) create Patient, (2) call classifier, (3) create TriageTicket with ai_recommended and final priority, (4) assign sequential ticket_number (per-day counter), (5) log TICKET_CREATED audit event, (6) return `RegistrationResult`

### Backend — API

- [ ] T027 [US1] Implement `POST /api/v1/registrations` in `backend/src/api/v1/registrations.py` — validate request with Pydantic, inject `RegistrationService` + `ClaudeTriageClassifier`, call service, broadcast `TICKET_ADDED` event via `ConnectionManager`, return 201 with full `RegistrationResult`
- [ ] T028 [P] [US1] Implement `GET /api/v1/tickets/{ticket_id}` in `backend/src/api/v1/tickets.py` — return full ticket detail including patient, override history, status; requires any authenticated role

### Frontend — Services & Routing

- [ ] T029 [P] [US1] Implement HTTP client in `frontend/src/services/api.ts` — axios instance with `VITE_API_URL` base, JWT Bearer interceptor (reads token from Zustand auth store), 401 handler (redirect to login)
- [ ] T030 [P] [US1] Create auth store in `frontend/src/stores/authStore.ts` using Zustand — `token`, `user`, `login(credentials)`, `logout()`, `isAuthenticated`; persist token to localStorage
- [ ] T031 [P] [US1] Configure React Router in `frontend/src/App.tsx` — routes: `/login` (public), `/registration` (RECEPTIONIST/ADMIN), `/queue` (MEDICAL/RECEPTIONIST/ADMIN), `/display` (public); `ProtectedRoute` wrapper component

### Frontend — Components & Pages

- [ ] T032 [P] [US1] Create `PatientForm` component in `frontend/src/components/PatientForm/index.tsx` — fields: nome, data nasc / idade estimada (toggle), sexo (M/F/NI), queixa principal (textarea), sinais vitais (PA, FC, FR, SpO2, temp, glicemia — all optional); form validation with error messages
- [ ] T033 [P] [US1] Create `TriageResult` component in `frontend/src/components/TriageResult/index.tsx` — displays: priority badge with color (Vermelho/Laranja/Amarelo/Verde), priority name + max wait time, alarm signs list (chips), AI justification text, ticket number, timestamp
- [ ] T034 [US1] Create `RegistrationPage` in `frontend/src/pages/RegistrationPage/index.tsx` — compose `PatientForm` + `TriageResult`; on form submit call `POST /api/v1/registrations`; show loading state during AI classification; show `TriageResult` after success; reset form for next patient

### Tests

- [ ] T035 [P] [US1] Write unit tests for `RegistrationService` using `MockTriageClassifier` in `backend/tests/unit/test_registration_service.py` — test: ticket created with correct priority, ticket_number increments, audit log TICKET_CREATED event written
- [ ] T036 [P] [US1] Write unit tests for `ClaudeTriageClassifier` with mocked Anthropic SDK in `backend/tests/unit/test_triage_classifier.py` — test: structured output parsed correctly, circuit breaker returns P2 on API error
- [ ] T037 [US1] Write integration test for full US1 flow in `backend/tests/integration/test_registration_flow.py` — `POST /api/v1/registrations` with elderly patient + fracture → assert response has `priority=1`, `alarm_signs` not empty, `ticket_number > 0`, `audit_log` entry exists
- [ ] T038 [P] [US1] Write component tests for `PatientForm` in `frontend/tests/PatientForm.test.tsx` — test: required fields validation, form submission calls API, error state displayed
- [ ] T039 [P] [US1] Write component tests for `TriageResult` in `frontend/tests/TriageResult.test.tsx` — test: correct color per priority level, alarm signs rendered, justification text displayed

**Checkpoint US1**: Registrar paciente → ver recomendação de prioridade → ficha gerada com número único → aparece na fila.

---

## Phase 4: User Story 2 — Substituição de Prioridade (Priority: P2)

**Goal**: Recepcionista substitui a prioridade recomendada com justificativa obrigatória; auditoria registrada.

**Independent Test**: Com ficha P3 existente, `PATCH /api/v1/tickets/{id}/priority` com `new_priority=2` e `reason` preenchida retorna ficha atualizada; `GET /api/v1/audit/{id}` mostra evento `PRIORITY_OVERRIDE` com valores anterior e novo.

### Backend

- [ ] T040 [P] [US2] Add `override_priority` method to `QueueService` in `backend/src/services/queue_service.py` — validate: ticket status is WAITING (reject if IN_SERVICE/terminal), reason is non-empty when new_priority ≠ ai_recommended_priority; update ticket fields; call `AuditService.log_event(PRIORITY_OVERRIDE)`
- [ ] T041 [US2] Implement `PATCH /api/v1/tickets/{ticket_id}/priority` in `backend/src/api/v1/tickets.py` — roles: RECEPTIONIST, ADMIN; call `QueueService.override_priority`; broadcast `PRIORITY_CHANGED` event via `ConnectionManager.broadcast_queue`

### Frontend

- [ ] T042 [P] [US2] Create `PriorityOverride` modal component in `frontend/src/components/PriorityOverride/index.tsx` — priority selector (1–4 with color labels), mandatory reason textarea, submit disabled if reason empty, cancel button, shows current vs new priority
- [ ] T043 [US2] Integrate `PriorityOverride` into `RegistrationPage` — add "Substituir Prioridade" button on `TriageResult`; open modal on click; on submit call `PATCH /tickets/{id}/priority`; refresh `TriageResult` with updated priority and show override badge

### Tests

- [ ] T044 [P] [US2] Write unit tests for `QueueService.override_priority` in `backend/tests/unit/test_queue_service.py` — test: missing reason → raises validation error, IN_SERVICE ticket → raises conflict error, valid override → audit log written with old/new values
- [ ] T045 [US2] Write integration test for priority override in `backend/tests/integration/test_priority_override.py` — register patient, override P3→P2 with reason, assert response updated, assert audit log has PRIORITY_OVERRIDE event, assert GET /queue shows updated priority
- [ ] T046 [P] [US2] Write component tests for `PriorityOverride` in `frontend/tests/PriorityOverride.test.tsx` — test: submit blocked when reason empty, submit calls API with correct payload, cancel closes modal

**Checkpoint US2**: Substituir prioridade → auditoria registrada → fila reordenada → histórico visível.

---

## Phase 5: User Story 3 — Gestão da Fila (Priority: P3)

**Goal**: Equipe médica visualiza fila priorizada em tempo real e chama próximo paciente.

**Independent Test**: Com 3 fichas (P1, P3, P2 em ordem de registro), `GET /api/v1/queue` retorna [P1, P2, P3]. `POST /api/v1/queue/call-next` muda a P1 para IN_SERVICE, remove da fila; WS `/ws/queue` recebe evento `TICKET_CALLED`.

### Backend

- [ ] T047 [US3] Complete `QueueService` in `backend/src/services/queue_service.py` — `get_waiting_queue(session, priority_filter?)`: query `TriageTicket WHERE status=WAITING ORDER BY final_priority ASC, created_at ASC`; `call_next_patient(session, counter, called_by)`: fetch first WAITING ticket, set status=IN_SERVICE, log PATIENT_CALLED audit; `update_ticket_status(session, ticket_id, new_status, user)`: validate state machine transitions per data-model.md, log STATUS_CHANGED audit
- [ ] T048 [P] [US3] Implement `GET /api/v1/queue` in `backend/src/api/v1/queue.py` — roles: any authenticated; optional `priority` query param; return `QueueResponse` with ordered items including waiting_minutes calculated from created_at
- [ ] T049 [P] [US3] Implement `POST /api/v1/queue/call-next` in `backend/src/api/v1/queue.py` — roles: MEDICAL, ADMIN; call `QueueService.call_next_patient`; broadcast `TICKET_CALLED` via `broadcast_queue`; broadcast `PATIENT_CALLED` via `broadcast_panel`; return 404 if queue empty
- [ ] T050 [US3] Implement `PATCH /api/v1/tickets/{ticket_id}/status` in `backend/src/api/v1/tickets.py` — role guards per transition (WAITING→VOLUNTARY_EXIT: RECEPTIONIST/ADMIN; IN_SERVICE→ATTENDED: MEDICAL/ADMIN); call `QueueService.update_ticket_status`; broadcast `STATUS_CHANGED` via `broadcast_queue`
- [ ] T051 [P] [US3] Implement WS handler for `GET /ws/queue` in `backend/src/api/v1/ws.py` — authenticate via JWT `?token=` query param using `security.decode_token`; add to `queue_connections`; on connect send current queue snapshot; on disconnect remove from set

### Frontend

- [ ] T052 [P] [US3] Implement `useQueue` hook in `frontend/src/hooks/useQueue.ts` — TanStack Query for `GET /api/v1/queue` (30s stale time); WS connection to `/ws/queue`; on `TICKET_ADDED`/`PRIORITY_CHANGED`/`TICKET_CALLED`/`STATUS_CHANGED` → `queryClient.invalidateQueries(['queue'])`; expose `queue`, `isLoading`, `callNext(counter)`
- [ ] T053 [P] [US3] Create `QueuePanel` component in `frontend/src/components/QueuePanel/index.tsx` — renders ordered queue list; each row: ticket number, patient name, priority badge (color), chief complaint, waiting time, alarm signs count; "Chamar Próximo" button (MEDICAL role only); empty state message
- [ ] T054 [US3] Create `QueuePage` in `frontend/src/pages/QueuePage/index.tsx` — compose `QueuePanel` + `useQueue`; protected route for RECEPTIONIST/MEDICAL/ADMIN; counter input for MEDICAL before calling next patient

### Tests

- [ ] T055 [P] [US3] Write unit tests for `QueueService` ordering and state machine in `backend/tests/unit/test_queue_service.py` — test: P1 before P2 before P3, FIFO within same priority, invalid transition raises error, terminal status blocks further transitions
- [ ] T056 [US3] Write integration test for queue flow in `backend/tests/integration/test_queue_flow.py` — register 3 patients (P1, P3, P2 in order), assert GET /queue returns [P1, P2, P3]; call-next → assert first item is P1 with status IN_SERVICE; assert WS broadcast received
- [ ] T057 [P] [US3] Write component tests for `QueuePanel` in `frontend/tests/QueuePanel.test.tsx` — test: items rendered in priority order, call-next button visible for MEDICAL role only, empty state shown when no patients

**Checkpoint US3**: Fila ordenada por prioridade + chamada remove da fila + WS atualiza todos os clientes em < 1s.

---

## Phase 6: User Story 4 — Painel de Chamadas (Priority: P4)

**Goal**: Painel público exibe número da ficha e guichê em tempo real em até 3 segundos após chamada.

**Independent Test**: Após `POST /api/v1/queue/call-next`, WS `/ws/panel` recebe evento `PATIENT_CALLED` com `ticket_number` e `counter` em menos de 3 segundos (SC-005).

### Backend

- [ ] T058 [P] [US4] Implement WS handler for `GET /ws/panel` in `backend/src/api/v1/ws.py` — no authentication required (public display); add to `panel_connections`; on disconnect remove from set
- [ ] T059 [US4] Extend `POST /api/v1/queue/call-next` to broadcast `PATIENT_CALLED` event to `panel_connections` in `backend/src/api/v1/queue.py` — payload: `{event, ticket_number, patient_name, counter, called_at}`

### Frontend

- [ ] T060 [P] [US4] Implement `usePanel` hook in `frontend/src/hooks/usePanel.ts` — connect to `WS /ws/panel` without auth token; track `lastCall: {ticket_number, patient_name, counter, called_at} | null`; auto-reconnect with exponential backoff on disconnect
- [ ] T061 [P] [US4] Create `CallDisplay` component in `frontend/src/components/CallDisplay/index.tsx` — fullscreen layout; large bold text: "Ficha {ticket_number}"; subtitle: "{counter}"; patient name; called_at formatted as time; connection status indicator; idle state when no calls yet
- [ ] T062 [US4] Create `DisplayPage` in `frontend/src/pages/DisplayPage/index.tsx` — public route (no auth); fullscreen; compose `CallDisplay` + `usePanel`; dark background + high-contrast text for readability across the room

### Tests

- [ ] T063 [US4] Write integration test verifying SC-005 in `backend/tests/integration/test_queue_flow.py` — after `call-next`, assert `broadcast_panel` called with correct payload; assert `called_at` within 3s of request timestamp

**Checkpoint US4**: Painel exibe chamada em < 3s; reconecta automaticamente após queda de rede.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Requisitos que afetam múltiplas user stories e documentação final.

- [ ] T064 Create `README.md` at project root — project overview, prerequisites (Python 3.12, Node 20, PostgreSQL 16, Anthropic API key), quick start (2-command setup), architecture summary, link to specs/
- [ ] T065 [P] Create `backend/README.md` — dev setup, virtualenv, env vars table, running migrations, seeding, running tests, linting commands
- [ ] T066 [P] Create `frontend/README.md` — dev setup, env vars table, npm run dev / build / test commands
- [ ] T067 Create `backend/scripts/validate_manchester_cases.py` — iterate 40 cases from `backend/data/manchester_cases.json`, call `ClaudeTriageClassifier`, compare returned priority to expected, print accuracy percentage; exit non-zero if < 90% (SC-002 gate)
- [ ] T068 [P] Implement `GET /api/v1/audit/{ticket_id}` in `backend/src/api/v1/audit.py` — roles: any authenticated; return paginated `AuditLog` entries for ticket ordered by `performed_at DESC`; include `performed_by.full_name` in each entry
- [ ] T069 [P] Add duplicate patient detection in `backend/src/services/registration_service.py` — query: same full_name + same estimated age within 4h; if found, include `duplicate_warning: true` in `RegistrationResult`; do not block registration
- [ ] T070 [P] Implement structured JSON logging in `backend/src/core/logging.py` — configure structlog or standard logging with JSON formatter; apply `request_id` context to all service calls; use `INFO` for normal operations, `WARN` for circuit breaker trigger, `ERROR` for unhandled exceptions
- [ ] T071 [P] Configure CI pipeline in `.github/workflows/ci.yml` — jobs: `backend-lint` (ruff + mypy), `backend-test` (pytest), `frontend-lint` (eslint), `frontend-test` (vitest); trigger on push to `001-recepcao-triagem` and PRs to `main`
- [ ] T072 Run full `quickstart.md` validation: seed admin → login → register 3 patients (fratura fêmur P1, diarreia criança P2, torção dedo P3) → verify queue order [P1, P2, P3] → call-next → verify panel displays ticket number within 3s

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Sem dependências — iniciar imediatamente
- **Foundational (Phase 2)**: Depende da conclusão do Setup — **BLOQUEIA todas as user stories**
- **User Stories (Phases 3–6)**: Dependem da conclusão do Foundational
  - US1 (P1): Iniciar assim que Foundational estiver completo
  - US2 (P2): Depende de US1 (substitui prioridade de uma ficha existente)
  - US3 (P3): Depende de US1 (filas são compostas de fichas)
  - US4 (P4): Depende de US3 (painel reage ao call-next)
- **Polish (Phase 7)**: Depende das stories desejadas estarem completas

### Within Each Phase

- Models (T018–T020) antes do Migration (T021)
- Interface abstrata (T022) antes da implementação Claude (T023)
- Migration (T021) antes dos Services que usam DB (T026)
- Services (T026) antes dos Endpoints (T027)
- HTTP client (T029) + Auth store (T030) antes das Pages (T034)

### Parallel Opportunities

**Phase 1** (executar juntos):
```
T002 (backend init)    T003 (frontend init)
T004 (backend lint)    T005 (frontend lint)    T006 (backend .env)    T007 (frontend .env)
```

**Phase 2** (executar juntos após T008):
```
T009 (config.py)    T010 (database.py)    T011 (security.py)
```

**Phase 3 — Models** (executar juntos após T017):
```
T018 (Patient model)    T019 (TriageTicket model)    T020 (AuditLog model)
```

**Phase 3 — Services** (executar juntos após T021):
```
T022 (TriageClassifier ABC)    T024 (manchester_cases.json)    T025 (AuditService)
```

**Phase 3 — Frontend** (executar juntos após T016):
```
T029 (api.ts)    T030 (authStore)    T031 (Router)
T032 (PatientForm)    T033 (TriageResult)
```

**Phase 3 — Tests** (executar juntos após T027):
```
T035 (unit: ClassifierTest)    T036 (unit: RegistrationService)    T038 (component: PatientForm)    T039 (component: TriageResult)
```

---

## Implementation Strategy

### MVP First (User Story 1 Only) — 39 tasks

1. Complete Phase 1: Setup (T001–T007)
2. Complete Phase 2: Foundational (T008–T017)
3. Complete Phase 3: User Story 1 (T018–T039)
4. **PARAR E VALIDAR**: `python scripts/validate_manchester_cases.py` → ≥ 90% accuracy
5. Demo: recepcionista registra paciente → IA retorna prioridade → ficha gerada

### Incremental Delivery

1. MVP (US1) → validar SC-001 e SC-002
2. Adicionar US2 (override) → validar rastreabilidade de auditoria
3. Adicionar US3 (fila) → validar SC-003 e SC-006
4. Adicionar US4 (painel) → validar SC-005
5. Polish → README + CI + logging estruturado

---

## Notes

- `[P]` tasks = arquivos diferentes, sem dependências entre si no estágio atual
- Labels `[USn]` mapeiam cada task para a user story correspondente para rastreabilidade
- Cada user story é independentemente testável antes de avançar para a próxima
- Commits seguem Conventional Commits: `feat(us1): ...`, `test(us2): ...`, `docs: ...`
- Antes de qualquer merge: `pytest tests/ -v` + `npm run test` devem estar verdes
