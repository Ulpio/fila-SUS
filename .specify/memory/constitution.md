<!-- SYNC IMPACT REPORT
Version Change: N/A → 1.0.0 (preenchimento inicial do template)
Modified Principles: Nenhum (preenchimento inicial)
Added Sections: Core Principles (5), Padrões de Engenharia, Fluxo de Desenvolvimento, Governance
Removed Sections: Nenhuma
Templates Requiring Updates:
  - .specify/templates/plan-template.md — ✅ Constitution Check gates derivados dos princípios
  - .specify/templates/spec-template.md — ✅ Alinhamento de escopo verificado; sem alterações necessárias
  - .specify/templates/tasks-template.md — ✅ Tipos de tarefas alinhados com princípios; sem alterações necessárias
Follow-up TODOs: Nenhum — todos os placeholders resolvidos
-->

# fila-SUS Constitution

## Core Principles

### I. Arquitetura em Camadas

O código DEVE ser organizado em camadas com responsabilidades claramente definidas: apresentação,
aplicação, domínio e infraestrutura. Cada camada DEVE depender apenas das camadas internas;
dependências externas (banco de dados, APIs, UI) DEVEM estar isoladas na camada de infraestrutura.
Módulos DEVEM ser coesos e de baixo acoplamento. Nenhuma lógica de negócio pode residir em
controladores, rotas ou camadas de persistência.

**Rationale**: Separação de responsabilidades reduz o impacto de mudanças, facilita testes
isolados e permite evolução independente de cada camada.

### II. Clareza do Código

O código DEVE ser auto-explicativo por meio de nomes expressivos (variáveis, funções, classes,
módulos). Truques de linguagem que sacrifiquem legibilidade por brevidade são PROIBIDOS.
Funções DEVEM ter responsabilidade única e comprimento máximo de 40 linhas. Abstrações
prematuras são PROIBIDAS; complexidade adicional só é justificada quando uma necessidade real
for demonstrada.

**Rationale**: Código claro reduz o custo cognitivo de manutenção, facilita revisões e previne
bugs introduzidos por má interpretação do comportamento esperado.

### III. Documentação Obrigatória

Toda interface pública (funções, classes, módulos, endpoints de API) DEVE possuir documentação
descrevendo: propósito, parâmetros, retornos e exceções esperadas. O `README.md` DEVE estar
atualizado com instruções de instalação, configuração e uso. Decisões arquiteturais significativas
DEVEM ser registradas em ADRs (Architecture Decision Records) sob `docs/decisions/`.

**Rationale**: Documentação é parte do produto. Código sem documentação transfere o custo de
entendimento para cada leitura futura, multiplicando o esforço total ao longo do ciclo de vida.

### IV. Comentários Significativos

Comentários DEVEM explicar o PORQUÊ de uma decisão, nunca o QUÊ o código já expressa.
Comentários que descrevem o que o código faz são PROIBIDOS. Comentários DEVEM ser mantidos
sincronizados com o código; comentários desatualizados DEVEM ser removidos. TODOs técnicos
DEVEM incluir referência rastreável (e.g., `// TODO(#42): remover após migração de schema`).

**Rationale**: Comentários obsoletos ou redundantes criam ruído e desviam atenção. Comentários
sobre o PORQUÊ preservam contexto decisional que não pode ser inferido da leitura do código.

### V. Qualidade e Testabilidade

Todo código de domínio e serviço DEVE ser testável sem dependências externas (injeção de
dependências obrigatória). Novas funcionalidades DEVEM incluir testes unitários cobrindo casos
nominais e de erro. Código legado modificado DEVE receber cobertura antes da alteração. A build
DEVE estar verde antes de qualquer merge; testes falhando BLOQUEIAM merge.

**Rationale**: Testabilidade é uma propriedade de design — código não testável indica acoplamento
excessivo. Testes são a documentação executável do comportamento esperado.

## Padrões de Engenharia

- Linguagem e versão DEVEM ser fixadas no manifesto do projeto (e.g., `pyproject.toml`, `package.json`).
- Formatação e linting DEVEM ser automatizados via CI; conformidade de estilo não é responsabilidade do revisor.
- Dependências externas DEVEM ser justificadas; preferência por bibliotecas com manutenção ativa e licença compatível.
- Variáveis de ambiente e segredos NUNCA devem ser versionados; DEVEM ser documentados em `.env.example`.
- Logs DEVEM ser estruturados (JSON) com níveis (`DEBUG`, `INFO`, `WARN`, `ERROR`) e contexto relevante.

## Fluxo de Desenvolvimento

- Toda funcionalidade DEVE ser desenvolvida em branch de feature (nunca diretamente em `main`).
- Pull Requests DEVEM referenciar a especificação (`spec.md`) e descrever o que foi implementado.
- Revisão de código é obrigatória para merge; o revisor DEVE verificar conformidade com esta constituição.
- Commits DEVEM ser atômicos e descritivos (Conventional Commits recomendado).
- Documentação DEVE ser atualizada no mesmo commit/PR que a funcionalidade que a requer.

## Governance

Esta constituição é o contrato de qualidade do projeto `fila-SUS` e tem precedência sobre
preferências individuais. Alterações requerem: (1) proposta documentada, (2) revisão por pelo
menos um membro do time, (3) incremento de versão conforme regras abaixo, (4) atualização dos
templates afetados.

**Versionamento**:
- MAJOR: Remoção ou redefinição incompatível de princípio existente.
- MINOR: Novo princípio ou seção adicionada com impacto material.
- PATCH: Clarificações, correções de texto, refinamentos não-semânticos.

Conformidade é verificada em code reviews e na etapa "Constitution Check" de cada plano de
implementação (`plan.md`). Violações DEVEM ser registradas com justificativa no plano.

**Version**: 1.0.0 | **Ratified**: 2026-05-29 | **Last Amended**: 2026-05-29
