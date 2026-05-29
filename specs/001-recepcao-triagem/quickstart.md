# Quickstart: Sistema de Recepção e Triagem Inteligente — UPA/UBS

**Branch**: `001-recepcao-triagem` | **Date**: 2026-05-29

## Pré-requisitos

- Python 3.12+
- Node.js 20+
- PostgreSQL 16
- Chave de API Anthropic (`ANTHROPIC_API_KEY`)

## Setup Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
cp .env.example .env               # preencher variáveis abaixo
```

**Variáveis de ambiente** (`.env`):
```
DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/filasus
ANTHROPIC_API_KEY=sk-ant-...
SECRET_KEY=<string aleatória, 32+ chars>
ACCESS_TOKEN_EXPIRE_MINUTES=60
```

```bash
# Criar banco e rodar migrações
alembic upgrade head

# Seed de usuário admin (primeiro acesso)
python scripts/seed_admin.py

# Iniciar servidor de desenvolvimento
uvicorn src.main:app --reload --port 8000
```

Documentação da API disponível em `http://localhost:8000/docs`

## Setup Frontend

```bash
cd frontend
cp .env.example .env               # ajustar VITE_API_URL se necessário
npm install
npm run dev                        # http://localhost:5173
```

**Variáveis de ambiente** (`.env`):
```
VITE_API_URL=http://localhost:8000/api/v1
VITE_WS_URL=ws://localhost:8000
```

## Validação do Fluxo Principal (US1 → US3)

### 1. Autenticar como recepcionista

```bash
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}'
# Guardar access_token
```

### 2. Registrar paciente e obter triagem

```bash
curl -X POST http://localhost:8000/api/v1/registrations \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "patient": {"full_name": "Teste Paciente", "estimated_age": 67, "sex": "M"},
    "chief_complaint": "Queda com dor intensa no quadril, incapaz de andar",
    "vital_signs": {"pa": "90/60 mmHg", "fc": 112, "fr": 22, "spo2": 96, "temp": 36.8, "glucose": null}
  }'
# Esperado: priority=1 (Vermelho), alarm_signs inclui "hipotensão" e "taquicardia"
```

### 3. Consultar fila

```bash
curl http://localhost:8000/api/v1/queue \
  -H "Authorization: Bearer <token>"
# Esperado: paciente acima aparece no topo da fila com priority=1
```

### 4. Chamar próximo paciente

```bash
curl -X POST http://localhost:8000/api/v1/queue/call-next \
  -H "Authorization: Bearer <token>" \
  -d '{"counter": "Guichê 1"}'
# Esperado: ticket_number retornado; paciente sai da fila
```

## Executar Testes

```bash
# Backend
cd backend
pytest tests/ -v

# Frontend
cd frontend
npm run test
```

## Verificar Casos de Referência Manchester

O script abaixo executa os 40 casos clínicos do protocolo Manchester contra o agente de IA
e verifica se a taxa de acerto é ≥ 90% (SC-002):

```bash
cd backend
python scripts/validate_manchester_cases.py --cases data/manchester_cases.json
# Output: "Acurácia: 38/40 (95%) ✓" ou lista de casos divergentes
```
