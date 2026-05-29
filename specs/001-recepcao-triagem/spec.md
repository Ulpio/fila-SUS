# Feature Specification: Sistema de Recepção e Triagem Inteligente — UPA/UBS

**Feature Branch**: `001-recepcao-triagem`

**Created**: 2026-05-29

**Status**: Draft

## User Scenarios & Testing

### User Story 1 — Registro e Triagem de Paciente (Priority: P1)

O recepcionista registra um paciente que chega à unidade. Informa dados básicos (nome, idade, sexo),
queixa principal e sinais vitais disponíveis. O sistema analisa as informações, detecta sinais de
alarme e recomenda automaticamente um nível de prioridade Manchester (1–4), com justificativa clínica
exibida na tela. O recepcionista confirma ou substitui a prioridade e uma ficha numerada é gerada.

**Why this priority**: É o fluxo central do sistema — sem triagem não existe fila organizada nem
atendimento prioritário. Todos os outros stories dependem deste.

**Independent Test**: Registrar um paciente com queixa de dor torácica + hipotensão e verificar que
o sistema recomenda Prioridade 1 (Vermelho) com justificativa clínica visível. A ficha deve ser
gerada com número único e aparecer na fila imediatamente.

**Acceptance Scenarios**:

1. **Given** um recepcionista autenticado na tela de registro, **When** informa nome, 67 anos, sexo M,
   queixa "queda com dor intensa no quadril", FC 112 bpm, PA 90/60 mmHg, **Then** o sistema recomenda
   Prioridade 1 (Vermelho — Emergência), exibe sinais de alarme detectados ("hipotensão", "taquicardia")
   e gera ficha com número único.

2. **Given** um recepcionista autenticado, **When** informa paciente 35 anos, queixa "torção no dedo",
   sinais vitais normais, sem sinais de alarme, **Then** o sistema recomenda Prioridade 3
   (Amarelo — Menor Urgência) e gera a ficha correspondente.

3. **Given** sinais vitais parcialmente informados, **When** o recepcionista submete o registro
   omitindo a pressão arterial, **Then** o sistema ancora a classificação nos dados disponíveis e
   sinaliza os campos faltantes sem bloquear o registro.

---

### User Story 2 — Substituição de Prioridade pelo Recepcionista (Priority: P2)

Após receber a recomendação do sistema, o recepcionista pode alterar manualmente o nível de
prioridade. A substituição exige justificativa textual obrigatória e é registrada com timestamp
e identificação do usuário para auditoria.

**Why this priority**: Recepcionistas observam sinais que formulários não capturam (paciente
visivelmente pálido, agitado, acompanhado por familiar em pânico). A substituição é uma
salvaguarda clínica essencial; sem ela o sistema seria rígido demais para uso real.

**Independent Test**: Com uma ficha gerada com Prioridade 3, o recepcionista altera para Prioridade 2
informando justificativa. O histórico da ficha deve mostrar o valor original, o valor alterado,
a justificativa e o horário da modificação.

**Acceptance Scenarios**:

1. **Given** uma ficha com Prioridade 3 recomendada pelo sistema, **When** o recepcionista seleciona
   Prioridade 2 e informa "paciente com aparência de desconforto respiratório não captado nos sinais",
   **Then** a fila é reordenada imediatamente e o log de auditoria registra a substituição.

2. **Given** o recepcionista tenta alterar a prioridade sem informar justificativa, **Then** o
   sistema bloqueia a ação e exibe mensagem de campo obrigatório.

---

### User Story 3 — Gestão da Fila de Atendimento (Priority: P3)

A equipe médica visualiza a fila de pacientes aguardando, ordenada por prioridade (1 antes de 4) e,
dentro do mesmo nível, por ordem de chegada. A equipe chama o próximo paciente pelo sistema, que
atualiza o status da ficha e notifica a recepção.

**Why this priority**: A fila organizada é o produto final visível para a equipe clínica. Sem ela,
a triagem existe apenas no cadastro, não impacta o atendimento real.

**Independent Test**: Com 3 pacientes na fila (P1, P3, P2 em ordem de chegada), verificar que a
fila exibe P1 primeiro, P2 segundo, P3 terceiro. Chamar o P1 deve removê-lo da fila de espera e
mudar seu status para "Em Atendimento".

**Acceptance Scenarios**:

1. **Given** fila com pacientes de prioridades mistas, **When** a equipe acessa o painel de fila,
   **Then** os pacientes aparecem ordenados: todos P1 antes de P2, todos P2 antes de P3, etc.;
   empates resolvidos por horário de chegada (FIFO).

2. **Given** a equipe clica em "Chamar próximo", **When** o sistema processa, **Then** o paciente
   de maior prioridade tem seu status alterado para "Em Atendimento" e some da fila de espera;
   o painel de chamadas exibe o nome/número da ficha.

3. **Given** um paciente em espera decide sair, **When** o recepcionista marca a ficha como
   "Saída Voluntária", **Then** o paciente é removido da fila e o evento é registrado.

---

### User Story 4 — Painel de Chamadas para Pacientes (Priority: P4)

Um painel público (tela na sala de espera) exibe o número da ficha e o guichê chamados, permitindo
que pacientes acompanhem sua vez sem precisar perguntar ao recepcionista.

**Why this priority**: Melhora a experiência do paciente e reduz interrupções na recepção, mas não
é bloqueante para o funcionamento do sistema de triagem.

**Independent Test**: Após a equipe chamar um paciente via User Story 3, o painel deve exibir o
número da ficha chamada em até 3 segundos, sem necessidade de atualização manual.

**Acceptance Scenarios**:

1. **Given** a equipe chama o paciente de ficha nº 042, **When** o chamado é processado, **Then**
   o painel exibe "Ficha 042 — Guichê 1" em até 3 segundos.

2. **Given** o painel está exibindo o chamado, **When** passam 30 segundos sem novo chamado,
   **Then** o painel mantém o último chamado visível (não limpa automaticamente).

---

### Edge Cases

- O que acontece quando dois pacientes chegam com a mesma prioridade ao mesmo tempo?
  → Desempate por ordem de registro (timestamp).
- Como o sistema trata sinais vitais fora dos intervalos fisiológicos esperados (entrada inválida)?
  → O sistema alerta o recepcionista e solicita confirmação antes de prosseguir.
- O que ocorre se o agente de triagem não conseguir classificar o caso com confiança suficiente?
  → O sistema recomenda a faixa de prioridade mais conservadora disponível e sinaliza revisão
  humana obrigatória antes de gerar a ficha.
- Um mesmo paciente pode ser registrado mais de uma vez (duplicata)?
  → O sistema alerta sobre possível duplicata ao detectar mesmo nome e data de nascimento em
  menos de 4 horas, mas não bloqueia o registro.

## Requirements

### Functional Requirements

- **FR-001**: O sistema DEVE permitir o registro de um paciente com: nome completo, data de
  nascimento (ou idade estimada), sexo, queixa principal em texto livre, e sinais vitais
  (PA, FC, FR, SpO2, temperatura, glicemia capilar — todos opcionais individualmente).
- **FR-002**: O sistema DEVE classificar automaticamente a prioridade Manchester (1–4) com base
  na queixa principal e nos sinais de alarme identificados, usando o protocolo Manchester adaptado
  para o Brasil como base de conhecimento.
- **FR-003**: O sistema DEVE exibir, junto à recomendação de prioridade, a lista de sinais de
  alarme detectados e a justificativa clínica resumida que fundamentou a classificação.
- **FR-004**: O sistema DEVE gerar uma ficha numerada única para cada paciente registrado,
  contendo: número sequencial, prioridade, cor do nível, horário de chegada e nome do paciente.
- **FR-005**: O recepcionista DEVE poder substituir a prioridade recomendada por qualquer outro
  nível, sendo obrigatório informar justificativa textual para concluir a alteração.
- **FR-006**: O sistema DEVE manter fila de espera ordenada por prioridade (1 > 2 > 3 > 4) e,
  dentro do mesmo nível, por horário de chegada (FIFO).
- **FR-007**: A equipe médica DEVE poder chamar o próximo paciente da fila, alterando seu status
  para "Em Atendimento" e removendo-o da fila de espera.
- **FR-008**: O sistema DEVE registrar em log imutável: criação de ficha, prioridade recomendada,
  prioridade final, eventuais substituições (com justificativa, usuário e timestamp), chamadas e
  encerramento de atendimento.
- **FR-009**: O sistema DEVE exibir painel de chamadas em tempo real com número de ficha e guichê
  correspondente ao último paciente chamado.
- **FR-010**: O recepcionista DEVE poder atualizar o status de uma ficha para: "Aguardando",
  "Em Atendimento", "Atendido" ou "Saída Voluntária".

### Key Entities

- **Paciente**: Dados demográficos (nome, data de nascimento, sexo), identificador único.
- **Ficha de Triagem**: Número sequencial, vínculo com paciente, queixa principal, sinais vitais
  informados, sinais de alarme detectados, prioridade recomendada pelo sistema, prioridade final,
  justificativa de substituição (se houver), status atual, timestamps de cada transição de status.
- **Fila de Espera**: Coleção ordenada de fichas no status "Aguardando", atualizável em tempo real.
- **Usuário do Sistema**: Login, nome, perfil (recepcionista / equipe médica / administrador),
  histórico de ações realizadas.
- **Log de Auditoria**: Registro imutável de cada evento relevante (campos alterados, usuário,
  timestamp, valores anterior e posterior).

## Success Criteria

### Measurable Outcomes

- **SC-001**: O recepcionista consegue registrar um paciente e visualizar a recomendação de
  prioridade em menos de 2 minutos a partir da chegada do paciente ao balcão.
- **SC-002**: O sistema classifica corretamente pelo menos 90% dos casos clínicos validados contra
  o conjunto de referência do protocolo Manchester adaptado para o Brasil.
- **SC-003**: A fila de espera reflete alterações (novo registro, chamada, substituição de
  prioridade) em tempo real, sem necessidade de atualização manual da página.
- **SC-004**: 100% das substituições de prioridade são rastreáveis: contêm usuário, timestamp,
  prioridade anterior e prioridade alterada com justificativa.
- **SC-005**: O painel de chamadas exibe o chamado em até 3 segundos após a ação da equipe médica.
- **SC-006**: O sistema suporta pelo menos 30 fichas ativas simultâneas na fila sem degradação
  visível de desempenho.

## Assumptions

- O sistema atende uma única unidade de saúde (UPA ou UBS) por instalação; suporte multi-unidade
  está fora do escopo desta versão.
- A classificação de prioridade é realizada por agente de IA guiado pelo protocolo Manchester
  adaptado para o Brasil, usando os casos clínicos de referência como base de conhecimento.
- Usuários do sistema possuem contas previamente cadastradas; o fluxo de cadastro de usuários
  não faz parte desta especificação.
- A ficha gerada pelo sistema é digital; impressão física é desejável mas não é requisito desta versão.
- Todos os usuários (recepcionistas e equipe médica) acessam o sistema via navegador web em
  dispositivos da unidade de saúde (não há requisito de acesso mobile externo).
- Dados dos pacientes são armazenados localmente na unidade; integração com sistemas nacionais
  de saúde (RNDS, e-SUS) está fora do escopo desta versão.
