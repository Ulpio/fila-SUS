# API Contracts: Sistema de Recepção e Triagem Inteligente — UPA/UBS

**Branch**: `001-recepcao-triagem` | **Date**: 2026-05-29
**Base URL**: `/api/v1`
**Auth**: Bearer JWT em todas as rotas (exceto `/auth/login`)

---

## Auth

### POST /auth/login

Autentica um usuário e retorna um token JWT.

**Request**
```json
{
  "username": "maria.recepcao",
  "password": "senhaSegura123"
}
```

**Response 200**
```json
{
  "access_token": "<jwt>",
  "token_type": "bearer",
  "expires_in": 3600,
  "user": {
    "id": "uuid",
    "username": "maria.recepcao",
    "full_name": "Maria Silva",
    "role": "RECEPTIONIST"
  }
}
```

**Errors**: `401` credenciais inválidas | `403` conta desativada

---

### GET /auth/me

Retorna o perfil do usuário autenticado.

**Response 200**
```json
{
  "id": "uuid",
  "username": "maria.recepcao",
  "full_name": "Maria Silva",
  "role": "RECEPTIONIST"
}
```

---

## Registration (Registro + Triagem)

### POST /registrations

Registra um paciente, executa a triagem por IA e gera a ficha. Operação atômica.

**Roles**: RECEPTIONIST, ADMIN

**Request**
```json
{
  "patient": {
    "full_name": "João da Silva",
    "birth_date": "1957-03-14",
    "sex": "M"
  },
  "chief_complaint": "Queda com dor intensa no quadril, incapaz de andar",
  "vital_signs": {
    "pa": "90/60 mmHg",
    "fc": 112,
    "fr": 22,
    "spo2": 96,
    "temp": 36.8,
    "glucose": null
  }
}
```

- `patient.birth_date` OU `patient.estimated_age` (INTEGER) — um dos dois obrigatório
- `vital_signs` — objeto completo opcional; campos individuais são nullable
- `chief_complaint` — obrigatório, texto livre

**Response 201**
```json
{
  "ticket": {
    "id": "uuid",
    "ticket_number": 42,
    "status": "WAITING",
    "final_priority": 1,
    "ai_recommended_priority": 1,
    "ai_justification": "Hipotensão (PA 90/60) e taquicardia (FC 112) em idoso com trauma ortopédico indicam choque inicial. Risco imediato de tromboembolismo.",
    "detected_alarm_signs": ["hipotensão", "taquicardia", "dor intensa", "incapacidade de deambular"],
    "override_reason": null,
    "created_at": "2026-05-29T20:05:00Z"
  },
  "patient": {
    "id": "uuid",
    "full_name": "João da Silva",
    "birth_date": "1957-03-14",
    "sex": "M"
  },
  "priority_label": {
    "level": 1,
    "name": "Emergência",
    "color": "VERMELHO",
    "max_wait": "Imediato"
  }
}
```

**Errors**: `400` dados inválidos | `422` violação de schema | `503` agente de IA indisponível

---

## Tickets (Fichas)

### GET /tickets/{ticket_id}

Retorna o detalhe completo de uma ficha.

**Roles**: RECEPTIONIST, MEDICAL, ADMIN

**Response 200**
```json
{
  "id": "uuid",
  "ticket_number": 42,
  "patient": { "id": "uuid", "full_name": "João da Silva", "sex": "M" },
  "chief_complaint": "...",
  "vital_signs": { "pa": "90/60 mmHg", "fc": 112, ... },
  "detected_alarm_signs": ["hipotensão", "taquicardia"],
  "ai_recommended_priority": 1,
  "ai_justification": "...",
  "final_priority": 1,
  "override_reason": null,
  "overridden_by": null,
  "overridden_at": null,
  "status": "WAITING",
  "registered_by": { "id": "uuid", "full_name": "Maria Silva" },
  "created_at": "2026-05-29T20:05:00Z",
  "status_updated_at": "2026-05-29T20:05:00Z"
}
```

---

### PATCH /tickets/{ticket_id}/priority

Substitui a prioridade recomendada pela IA. Justificativa obrigatória.

**Roles**: RECEPTIONIST, ADMIN

**Request**
```json
{
  "new_priority": 2,
  "reason": "Paciente apresenta dificuldade respiratória visível não captada nos sinais vitais informados"
}
```

**Response 200** — ticket atualizado (mesmo schema do GET /tickets/{id})

**Errors**: `400` reason ausente | `409` ticket não está em WAITING | `403` perfil sem permissão

---

### PATCH /tickets/{ticket_id}/status

Atualiza o status da ficha.

**Roles**:
- WAITING → IN_SERVICE: MEDICAL, ADMIN
- WAITING → VOLUNTARY_EXIT: RECEPTIONIST, ADMIN
- IN_SERVICE → ATTENDED: MEDICAL, ADMIN
- IN_SERVICE → WAITING: MEDICAL, ADMIN

**Request**
```json
{
  "new_status": "VOLUNTARY_EXIT"
}
```

**Response 200** — ticket atualizado

**Errors**: `409` transição inválida | `403` perfil sem permissão para esta transição

---

## Queue (Fila)

### GET /queue

Retorna a fila de espera ordenada (WAITING, final_priority ASC, created_at ASC).

**Roles**: RECEPTIONIST, MEDICAL, ADMIN

**Query params**: `priority` (1-4, filtra por nível) | `limit` (default 50)

**Response 200**
```json
{
  "total": 8,
  "items": [
    {
      "ticket_id": "uuid",
      "ticket_number": 7,
      "patient_name": "João da Silva",
      "final_priority": 1,
      "priority_label": { "name": "Emergência", "color": "VERMELHO" },
      "chief_complaint": "Queda com dor intensa no quadril",
      "detected_alarm_signs": ["hipotensão", "taquicardia"],
      "waiting_since": "2026-05-29T20:05:00Z",
      "waiting_minutes": 4
    }
  ]
}
```

---

### POST /queue/call-next

Chama o próximo paciente (maior prioridade + mais antigo). Muda status para IN_SERVICE.

**Roles**: MEDICAL, ADMIN

**Request** (optional)
```json
{
  "counter": "Guichê 1"
}
```

**Response 200**
```json
{
  "ticket_id": "uuid",
  "ticket_number": 7,
  "patient_name": "João da Silva",
  "final_priority": 1,
  "counter": "Guichê 1",
  "called_at": "2026-05-29T20:09:00Z"
}
```

**Errors**: `404` fila vazia

---

## Audit Log

### GET /audit/{ticket_id}

Retorna o histórico de auditoria de uma ficha, mais recente primeiro.

**Roles**: ADMIN, MEDICAL (leitura própria), RECEPTIONIST (leitura própria)

**Response 200**
```json
{
  "items": [
    {
      "id": "uuid",
      "event_type": "PRIORITY_OVERRIDE",
      "old_value": { "priority": 3 },
      "new_value": { "priority": 2, "reason": "Dificuldade respiratória visível" },
      "performed_by": { "id": "uuid", "full_name": "Maria Silva" },
      "performed_at": "2026-05-29T20:06:00Z"
    },
    {
      "id": "uuid",
      "event_type": "TICKET_CREATED",
      "old_value": null,
      "new_value": { "ticket_number": 42, "ai_priority": 3, "final_priority": 3 },
      "performed_by": { "id": "uuid", "full_name": "Maria Silva" },
      "performed_at": "2026-05-29T20:05:00Z"
    }
  ]
}
```

---

## WebSocket Channels

### WS /ws/queue

Canal de broadcast para atualização em tempo real da fila. Usado pela view de Gestão da Fila (US3).

**Connection**: `ws://<host>/ws/queue?token=<jwt>`

**Auth**: token JWT no query param (WS não suporta Authorization header de forma padrão)

**Server → Client messages**:

```json
// Novo paciente registrado
{ "event": "TICKET_ADDED", "ticket": { ...same as queue item schema... } }

// Prioridade substituída — reordenar fila
{ "event": "PRIORITY_CHANGED", "ticket_id": "uuid", "new_priority": 2 }

// Paciente chamado — remover da fila
{ "event": "TICKET_CALLED", "ticket_id": "uuid" }

// Status alterado (saída voluntária, etc.)
{ "event": "STATUS_CHANGED", "ticket_id": "uuid", "new_status": "VOLUNTARY_EXIT" }
```

---

### WS /ws/panel

Canal de broadcast para o painel público de chamadas (US4). Read-only para clientes.

**Connection**: `ws://<host>/ws/panel` (sem autenticação — tela pública)

**Server → Client messages**:

```json
// Paciente chamado
{
  "event": "PATIENT_CALLED",
  "ticket_number": 42,
  "patient_name": "João da Silva",
  "counter": "Guichê 1",
  "called_at": "2026-05-29T20:09:00Z"
}
```

---

## Error Schema (padrão)

```json
{
  "detail": "Mensagem descritiva do erro",
  "code": "ERROR_CODE",
  "field": "nome_do_campo"
}
```

**HTTP Status Codes usados**:
- `200` OK | `201` Created | `400` Bad Request | `401` Unauthorized
- `403` Forbidden | `404` Not Found | `409` Conflict | `422` Unprocessable Entity
- `503` Service Unavailable (agente IA indisponível)
