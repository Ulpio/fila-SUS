# Research: Sistema de Recepção e Triagem Inteligente — UPA/UBS

**Branch**: `001-recepcao-triagem` | **Date**: 2026-05-29

## Decision 1: Motor de Classificação de Triagem — LLM (Claude)

**Decision**: Usar Claude claude-haiku-4-5 (Anthropic) via Anthropic Python SDK como motor de classificação da triagem de pacientes.

**Rationale**:
- O Protocolo Manchester exige raciocínio sobre queixas em texto livre; um motor de regras fixas não cobre a variabilidade clínica real
- Claude claude-haiku-4-5 é rápido o suficiente (≤ 8s) e econômico para uso em alta frequência (cada registro gera uma chamada)
- O JSON de casos clínicos fornecido (40 casos com prioridade, justificativa e sinais de alarme) é usado diretamente como exemplos few-shot no system prompt
- Output estruturado (JSON mode) garante respostas parseáveis e previsíveis
- A interface abstrata `TriageClassifier` permite substituir o provedor sem alterar a camada de serviço

**Alternatives considered**:
- Motor de regras (rule engine): Não lida com texto livre; brittle para variação clínica; descartado
- Modelo ML customizado: Exige dados rotulados, retraining e infra de ML — desproporcional para o escopo
- GPT-4 (OpenAI): Capacidade comparável, mas Anthropic SDK tem melhor suporte a structured output para uso clínico

**Testability**: `MockTriageClassifier` retorna prioridades fixas para testes unitários sem chamada de API.

---

## Decision 2: Comunicação em Tempo Real — WebSockets

**Decision**: WebSockets nativos do FastAPI para broadcasting de fila e painel de chamadas.

**Rationale**:
- Painel de chamadas (US4) e fila de gestão (US3) exigem push do servidor; polling violaria SC-003 e SC-005
- FastAPI tem suporte nativo a WebSocket sem dependências adicionais
- Dois canais de broadcast separados: `/ws/queue` (equipe) e `/ws/panel` (tela pública)
- Latência < 1s para atualizações de fila; < 3s para painel (SC-005 verificado)

**Alternatives considered**:
- Server-Sent Events (SSE): Unidirecional — suficiente para painel mas não para queue management interativo
- Polling (5s): Viola SC-003 (tempo real) e SC-005 (3s para painel)
- Redis Pub/Sub + WS: Adiciona infra desnecessária para escala de unidade única; pode ser adicionado se escala aumentar

---

## Decision 3: Backend — Python 3.12 + FastAPI

**Decision**: Python 3.12 com FastAPI como framework web do backend.

**Rationale**:
- Async nativo alinha com WebSocket e chamadas LLM (ambas operações I/O-bound)
- Pydantic v2 valida request/response com type safety em runtime
- FastAPI auto-gera documentação OpenAPI — cumpre Princípio III da Constituição
- Anthropic Python SDK é de primeiro tier; integração direta sem adaptadores
- SQLAlchemy 2.x async mantém acesso a banco isolado na camada de infraestrutura (Princípio I)

**Alternatives considered**:
- Django: Sync-first; WebSockets exigem Django Channels — overhead desnecessário
- Node.js + Express: Forte em real-time mas ecossistema LLM menos maduro em Python
- Flask: Não tem async nativo; menor type safety sem extensões

---

## Decision 4: Frontend — React 18 + TypeScript 5 + Vite

**Decision**: React 18 com TypeScript 5.x, build via Vite.

**Rationale**:
- Três views distintas (recepção, gestão de fila, painel público) mapeiam para três páginas React
- TanStack Query gerencia server state (dados da fila) com invalidação de cache automática
- Zustand para estado local de UI (formulário de registro, estado da conexão WS)
- Tailwind CSS para estilo consistente e semântico sem CSS customizado proliferando
- Vite oferece HMR rápido para desenvolvimento e build otimizado para produção

**Alternatives considered**:
- Next.js: SSR desnecessário para SPA intranet; adiciona complexidade sem benefício
- Vue.js: Viável, mas ecossistema menor para componentes healthcare
- SvelteKit: Menor familiaridade da equipe; risco em software de produção de saúde

---

## Decision 5: Banco de Dados — PostgreSQL 16

**Decision**: PostgreSQL 16 como storage principal.

**Rationale**:
- ACID compliance é obrigatório para log de auditoria imutável (FR-008)
- Colunas JSONB armazenam sinais vitais e sinais de alarme com flexibilidade sem schema prematuro
- Suporte async via asyncpg com SQLAlchemy 2.x
- Locking de linha previne race conditions em atualizações concorrentes de status de ficha

**Alternatives considered**:
- SQLite: Inadequado para acesso multi-usuário concorrente
- MongoDB: Sem transações ACID completas; risco para log de auditoria
- Redis (como fila): Insuficiente para registros duráveis de pacientes; opcional como message broker WS se necessário

---

## Decision 6: Autenticação — JWT com RBAC

**Decision**: JWT (python-jose) com Role-Based Access Control (RECEPTIONIST, MEDICAL, ADMIN).

**Rationale**:
- Stateless JWT alinha com arquitetura SPA + API REST
- Três papéis cobrem todos os atores do sistema: recepcionista registra, médico chama, admin gerencia usuários
- Tokens de curta duração (1h) com refresh token (24h) para sessões de plantão

**Alternatives considered**:
- Session-based auth: Requer state no servidor; mais complexo para múltiplas instâncias futuras
- OAuth2 externo: Sobrecarga desnecessária para sistema intranet de unidade única
