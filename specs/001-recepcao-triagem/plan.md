# Implementation Plan: Sistema de Recepção e Triagem Inteligente — UPA/UBS

**Branch**: `001-recepcao-triagem` | **Date**: 2026-05-29 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/001-recepcao-triagem/spec.md`

## Summary

Web application para recepção de UPA/UBS que registra pacientes, executa triagem inteligente
via LLM (Claude claude-haiku-4-5 com Protocolo Manchester), gera fichas numeradas e organiza a fila
por prioridade em tempo real. Recepcionistas podem substituir a prioridade recomendada (com
justificativa auditada). Equipe médica visualiza a fila priorizada e chama pacientes via painel
WebSocket. Painel público exibe chamadas em tempo real.

## Technical Context

**Language/Version**: Python 3.12 (backend) · TypeScript 5.x + React 18 (frontend)

**Primary Dependencies**:
- Backend: FastAPI 0.115, SQLAlchemy 2.x (async), Alembic, Pydantic v2, Anthropic SDK 0.28, python-jose, passlib[bcrypt], websockets
- Frontend: React 18, Vite 5, TanStack Query 5, Zustand 4, Tailwind CSS 3

**Storage**: PostgreSQL 16 (dados de pacientes, fichas, audit log via JSONB)

**Testing**: pytest + pytest-asyncio + httpx (backend) · Vitest + React Testing Library (frontend)

**Target Platform**: Linux server (intranet hospitalar) · Browsers: Chrome, Firefox, Edge

**Project Type**: web-service (FastAPI REST + WebSocket) + web-app (React SPA)

**Performance Goals**:
- Triagem completa (registro → recomendação): ≤ 10s (LLM latency dentro do SLA de 2min — SC-001)
- Atualização de fila via WebSocket: < 1s
- Painel de chamadas: < 3s (SC-005)

**Constraints**:
- Funcionar em LAN hospitalar sem acesso externo exceto para API Anthropic
- Chave ANTHROPIC_API_KEY nunca versionada — via `.env`
- Circuit breaker para indisponibilidade da API LLM (fallback para P2 + flag revisão manual)

**Scale/Scope**: Instalação única, ~10 usuários concorrentes, 30–100 fichas/dia, 30 fichas simultâneas na fila

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Princípio | Gate | Status | Observação |
|-----------|------|--------|------------|
| I. Arquitetura em Camadas | Lógica de negócio isolada de rotas e DB | ✅ PASSA | Services layer: `QueueService`, `TriageService`, `AuditService` — nenhuma lógica em rotas ou models |
| I. Arquitetura em Camadas | Dependências externas isoladas | ✅ PASSA | `ClaudeTriageClassifier` isola o SDK Anthropic; DB via SQLAlchemy repository pattern |
| II. Clareza do Código | Funções com responsabilidade única ≤ 40 linhas | ✅ PASSA | Enforced via ruff linter na CI; revisão obrigatória |
| II. Clareza do Código | Sem abstrações prematuras | ✅ PASSA | 2 layers claras (backend/frontend); sem monorepo multi-pacote desnecessário |
| III. Documentação Obrigatória | Interfaces públicas documentadas | ✅ PASSA | FastAPI auto-gera OpenAPI; docstrings obrigatórias nos services; ADR-001 criado |
| III. Documentação Obrigatória | README atualizado | ⚠️ PENDENTE | README.md a criar em tasks |
| IV. Comentários Significativos | Comentários explicam PORQUÊ, não QUÊ | ✅ PASSA | Enforced via code review; Manchester threshold values exigem WHY comments |
| V. Qualidade e Testabilidade | Injeção de dependências nos services | ✅ PASSA | `TriageClassifier` interface abstrata; `MockTriageClassifier` para testes |
| V. Qualidade e Testabilidade | Testes unitários para domínio e services | ✅ PASSA | Cobertos em Phase 4 (tasks) |

**Resultado**: Nenhuma violação bloqueante. README pendente é coberto nas tasks.

## Project Structure

### Documentation (this feature)

```text
specs/001-recepcao-triagem/
├── plan.md              # Este arquivo
├── research.md          # Decisões técnicas e trade-offs
├── data-model.md        # Entidades, campos, state machine
├── quickstart.md        # Setup e validação
├── contracts/
│   └── api.md           # REST + WebSocket contracts
└── tasks.md             # Gerado por /speckit-tasks
```

### Source Code (repository root)

```text
backend/
├── src/
│   ├── models/
│   │   ├── patient.py          # SQLAlchemy: Patient
│   │   ├── ticket.py           # SQLAlchemy: TriageTicket
│   │   ├── user.py             # SQLAlchemy: User
│   │   └── audit_log.py        # SQLAlchemy: AuditLog
│   ├── services/
│   │   ├── triage/
│   │   │   ├── classifier.py         # Abstract TriageClassifier interface
│   │   │   └── claude_classifier.py  # Claude claude-haiku-4-5 implementation
│   │   ├── queue_service.py          # Queue ordering + status transitions
│   │   └── audit_service.py          # Immutable audit log writer
│   ├── api/
│   │   └── v1/
│   │       ├── registrations.py  # POST /registrations
│   │       ├── tickets.py        # GET/PATCH /tickets
│   │       ├── queue.py          # GET /queue + POST /queue/call-next
│   │       ├── audit.py          # GET /audit/{ticket_id}
│   │       ├── ws.py             # WS /ws/queue + /ws/panel
│   │       └── auth.py           # POST /auth/login + GET /auth/me
│   └── core/
│       ├── config.py             # Settings via pydantic-settings
│       ├── database.py           # Async engine + session factory
│       └── security.py           # JWT creation + verification
├── tests/
│   ├── unit/
│   │   ├── test_queue_service.py
│   │   ├── test_triage_classifier.py  # uses MockTriageClassifier
│   │   └── test_audit_service.py
│   └── integration/
│       ├── test_registration_flow.py  # full US1 end-to-end
│       ├── test_priority_override.py  # US2
│       └── test_queue_flow.py         # US3
├── alembic/
│   └── versions/
├── scripts/
│   ├── seed_admin.py
│   └── validate_manchester_cases.py
├── data/
│   └── manchester_cases.json    # 40 casos referência para validação e few-shot
├── pyproject.toml
└── .env.example

frontend/
├── src/
│   ├── components/
│   │   ├── PatientForm/         # Formulário de registro + sinais vitais
│   │   ├── TriageResult/        # Exibição da recomendação + sinais alarme
│   │   ├── PriorityOverride/    # Modal substituição com campo justificativa
│   │   ├── QueuePanel/          # Lista priorizada da fila (US3)
│   │   └── CallDisplay/         # Painel público fullscreen (US4)
│   ├── pages/
│   │   ├── RegistrationPage/    # US1 + US2
│   │   ├── QueuePage/           # US3
│   │   └── DisplayPage/         # US4 (tela pública sem auth)
│   ├── services/
│   │   ├── api.ts               # HTTP client (axios + interceptors JWT)
│   │   └── socket.ts            # WebSocket client com reconexão automática
│   └── hooks/
│       ├── useQueue.ts          # TanStack Query + WS invalidation
│       └── usePanel.ts          # WS subscription para CallDisplay
├── tests/
│   ├── PatientForm.test.tsx
│   ├── QueuePanel.test.tsx
│   └── PriorityOverride.test.tsx
├── package.json
└── .env.example

docs/
└── decisions/
    └── 001-ai-triage-approach.md
```

**Structure Decision**: Opção 2 (Web application) — backend Python separado do frontend React.
Separação em dois diretórios raiz (`backend/`, `frontend/`) com contratos REST+WS entre eles.
Não há monorepo tooling desnecessário; cada lado tem seu próprio manifesto de dependências.
