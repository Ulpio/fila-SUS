# ADR-001: Abordagem de Triagem por IA — LLM com Protocolo Manchester

**Date**: 2026-05-29
**Status**: Accepted

## Context

O sistema de triagem precisa classificar queixas clínicas em texto livre nos níveis do Protocolo
Manchester (1–4). A entrada é heterogênea: "queda com dor no quadril", "falta de ar ao subir
escadas", "meu filho não para de chorar e tem febre". Isso descarta motores de regras simples
baseados em palavras-chave.

## Decision

Usar Claude claude-haiku-4-5 (Anthropic) como classificador. O system prompt contém:
1. As definições dos 4 níveis Manchester adaptados para o Brasil
2. Os 40 casos clínicos de referência como exemplos few-shot
3. Instrução de retorno em JSON estruturado: `{priority, alarm_signs, justification}`

A integração é encapsulada em `ClaudeTriageClassifier` que implementa a interface abstrata
`TriageClassifier`. Testes usam `MockTriageClassifier`.

## Consequences

- **Positivo**: Lida com texto livre; raciocínio clínico explicável via `justification`; testável via mock
- **Positivo**: Few-shot com os 40 casos referência garante calibração ao contexto brasileiro
- **Negativo**: Latência de 3–8s por chamada (aceitável dado SLA de 2min para registro completo)
- **Negativo**: Dependência de API externa — `503` retornado ao cliente se Anthropic indisponível
- **Mitigação**: Circuit breaker com fallback para prioridade conservadora (nível 2) + flag de revisão manual obrigatória
