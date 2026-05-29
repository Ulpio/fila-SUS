# Data Model: Sistema de Recepção e Triagem Inteligente — UPA/UBS

**Branch**: `001-recepcao-triagem` | **Date**: 2026-05-29

## Entities

### Patient (Paciente)

Dados demográficos do paciente. Criado uma vez; reutilizável em atendimentos futuros.

| Campo           | Tipo                  | Restrições                        | Descrição                                |
|-----------------|-----------------------|-----------------------------------|------------------------------------------|
| `id`            | UUID                  | PK, auto-gerado                   | Identificador único                      |
| `full_name`     | VARCHAR(200)          | NOT NULL                          | Nome completo                            |
| `birth_date`    | DATE                  | NULLABLE                          | Data de nascimento                       |
| `estimated_age` | SMALLINT              | NULLABLE, CHECK > 0               | Idade estimada quando birth_date ausente |
| `sex`           | ENUM(M, F, NI)        | NOT NULL                          | M=Masculino, F=Feminino, NI=Não Informado|
| `created_at`    | TIMESTAMPTZ           | NOT NULL, DEFAULT now()           | Timestamp de criação                     |

**Constraint**: Exatamente um de `birth_date` ou `estimated_age` deve ser preenchido.

---

### TriageTicket (Ficha de Triagem)

Registro de um episódio de atendimento. Uma ficha por visita. Contém a classificação de triagem,
status atual e histórico resumido de substituição de prioridade.

| Campo                    | Tipo                                                   | Restrições                    | Descrição                                           |
|--------------------------|--------------------------------------------------------|-------------------------------|-----------------------------------------------------|
| `id`                     | UUID                                                   | PK, auto-gerado               | Identificador único                                 |
| `ticket_number`          | INTEGER                                                | NOT NULL, UNIQUE por dia      | Número sequencial exibido ao paciente (ex.: 042)    |
| `patient_id`             | UUID                                                   | FK → Patient, NOT NULL        | Paciente vinculado                                  |
| `chief_complaint`        | TEXT                                                   | NOT NULL                      | Queixa principal em texto livre                     |
| `vital_signs`            | JSONB                                                  | NULLABLE                      | Ver estrutura abaixo                                |
| `detected_alarm_signs`   | JSONB (array de strings)                               | NOT NULL, DEFAULT '[]'        | Sinais de alarme detectados pelo agente             |
| `ai_recommended_priority`| SMALLINT                                               | NOT NULL, CHECK IN (1,2,3,4)  | Prioridade recomendada pelo agente de IA            |
| `ai_justification`       | TEXT                                                   | NOT NULL                      | Justificativa clínica gerada pelo agente            |
| `final_priority`         | SMALLINT                                               | NOT NULL, CHECK IN (1,2,3,4)  | Prioridade efetiva (pode diferir da IA)             |
| `override_reason`        | TEXT                                                   | NULLABLE                      | Obrigatório quando final_priority ≠ ai_recommended  |
| `overridden_by`          | UUID                                                   | FK → User, NULLABLE           | Recepcionista que substituiu a prioridade           |
| `overridden_at`          | TIMESTAMPTZ                                            | NULLABLE                      | Timestamp da substituição                           |
| `status`                 | ENUM(WAITING, IN_SERVICE, ATTENDED, VOLUNTARY_EXIT)   | NOT NULL, DEFAULT WAITING     | Status atual na fila                                |
| `registered_by`          | UUID                                                   | FK → User, NOT NULL           | Recepcionista que registrou                         |
| `created_at`             | TIMESTAMPTZ                                            | NOT NULL, DEFAULT now()       | Horário de chegada / registro                       |
| `status_updated_at`      | TIMESTAMPTZ                                            | NOT NULL, DEFAULT now()       | Última atualização de status                        |

**vital_signs JSONB structure**:
```json
{
  "pa":       "120/80 mmHg",
  "fc":       88,
  "fr":       18,
  "spo2":     98,
  "temp":     36.5,
  "glucose":  null
}
```
Todos os campos do JSONB são opcionais; valores `null` indicam campo não informado.

**Constraint**: `override_reason` NOT NULL quando `final_priority != ai_recommended_priority`.

---

### User (Usuário do Sistema)

Contas de acesso ao sistema. Gerenciadas pelo administrador.

| Campo           | Tipo                            | Restrições               | Descrição                                        |
|-----------------|---------------------------------|--------------------------|--------------------------------------------------|
| `id`            | UUID                            | PK, auto-gerado          | Identificador único                              |
| `username`      | VARCHAR(50)                     | NOT NULL, UNIQUE         | Login do usuário                                 |
| `full_name`     | VARCHAR(200)                    | NOT NULL                 | Nome completo para exibição                      |
| `role`          | ENUM(RECEPTIONIST, MEDICAL, ADMIN) | NOT NULL              | Perfil de acesso                                 |
| `password_hash` | VARCHAR(255)                    | NOT NULL                 | Hash bcrypt                                      |
| `is_active`     | BOOLEAN                         | NOT NULL, DEFAULT true   | Desativar em vez de deletar                      |
| `created_at`    | TIMESTAMPTZ                     | NOT NULL, DEFAULT now()  | Timestamp de criação da conta                    |

---

### AuditLog (Log de Auditoria)

Registro imutável de todos os eventos relevantes. Nunca atualizado nem deletado.

| Campo          | Tipo         | Restrições                 | Descrição                                              |
|----------------|--------------|----------------------------|--------------------------------------------------------|
| `id`           | UUID         | PK, auto-gerado            | Identificador único                                    |
| `entity_type`  | VARCHAR(50)  | NOT NULL                   | Tipo da entidade afetada (ex.: "TriageTicket")         |
| `entity_id`    | UUID         | NOT NULL                   | ID da entidade afetada                                 |
| `event_type`   | VARCHAR(50)  | NOT NULL                   | Tipo do evento (ver lista abaixo)                      |
| `old_value`    | JSONB        | NULLABLE                   | Estado anterior (null para criações)                   |
| `new_value`    | JSONB        | NOT NULL                   | Estado resultante                                      |
| `performed_by` | UUID         | FK → User, NOT NULL        | Usuário que executou a ação                            |
| `performed_at` | TIMESTAMPTZ  | NOT NULL, DEFAULT now()    | Timestamp do evento                                    |

**Event types**:
- `TICKET_CREATED` — ficha registrada (new_value: snapshot completo da ficha)
- `PRIORITY_OVERRIDE` — prioridade substituída (old_value: prioridade anterior; new_value: nova prioridade + justificativa)
- `STATUS_CHANGED` — status atualizado (old_value: status anterior; new_value: novo status)
- `PATIENT_CALLED` — equipe chamou paciente (new_value: {ticket_number, called_by, called_at})

---

## Relationships

```
Patient ──< TriageTicket   (1 paciente → N fichas, uma por visita)
User    ──< TriageTicket (registered_by)
User    ──< TriageTicket (overridden_by, optional)
User    ──< AuditLog    (performed_by)
```

---

## State Machine: TriageTicket.status

```
             registrado
                 │
           ┌─────▼──────┐
           │   WAITING   │──────────────────────────────┐
           └─────┬───────┘                              │
                 │ equipe chama                         │ paciente sai
           ┌─────▼──────────┐                  ┌────────▼──────────┐
           │  IN_SERVICE     │                  │  VOLUNTARY_EXIT   │ (terminal)
           └─────┬──────────┘                  └───────────────────┘
                 │ atendimento encerrado
           ┌─────▼──────┐
           │  ATTENDED   │ (terminal)
           └────────────┘
```

**Transições válidas**:
- `WAITING` → `IN_SERVICE`: ação "Chamar próximo" pela equipe médica
- `WAITING` → `VOLUNTARY_EXIT`: ação "Saída voluntária" pelo recepcionista
- `IN_SERVICE` → `ATTENDED`: ação "Encerrar atendimento" pela equipe médica
- `IN_SERVICE` → `WAITING`: ação "Devolver à fila" (edge case — paciente retorna à espera)

**Transições inválidas** (bloqueadas pela camada de serviço):
- `ATTENDED` → qualquer estado (terminal)
- `VOLUNTARY_EXIT` → qualquer estado (terminal)

---

## Queue Ordering Logic

A fila de espera é uma view computada sobre `TriageTicket WHERE status = 'WAITING'`, ordenada por:

```sql
ORDER BY final_priority ASC, created_at ASC
```

Prioridade 1 primeiro; empate resolvido por FIFO (horário de chegada).

---

## Indexes

| Tabela         | Campos                                    | Tipo    | Justificativa                                 |
|----------------|-------------------------------------------|---------|-----------------------------------------------|
| TriageTicket   | `status, final_priority, created_at`      | BTREE   | Query principal da fila de espera             |
| TriageTicket   | `patient_id`                              | BTREE   | Lookup fichas por paciente                    |
| TriageTicket   | `ticket_number, created_at::date`         | BTREE   | Número único por dia                          |
| AuditLog       | `entity_type, entity_id, performed_at`    | BTREE   | Consulta histórico de uma ficha               |
| AuditLog       | `performed_at`                            | BTREE   | Relatórios por período                        |
