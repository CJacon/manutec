# ETAPA 2: BACKLOG DO PRODUTO REFINADO

> **ManuTec** · Sistema de Controle e Gerenciamento de Manutenção de Equipamentos

---

## 1. Artefatos da Etapa 1

Consulte os seguintes artefatos da etapa anterior para alinhar o contexto e as decisões que fundamentam esta etapa.

| Artefato | Localização | Propósito |
| :---- | :---- | :---- |
| **Visão do Produto** | [`../01_descoberta/01_visao_do_produto.md`](../01_descoberta/01_visao_do_produto.md) | Estabelece a proposta de valor e diferencial competitivo |
| **Personas** | [`../01_descoberta/02_personas.md`](../01_descoberta/02_personas.md) | Define os públicos-alvo, dores e expectativas (Carlos, Marcos e Ana) |
| **Product Backlog (v1)** | [`../01_descoberta/03_product_backlog.md`](../01_descoberta/03_product_backlog.md) | Lista as funcionalidades preliminares (F1 a F10), sua priorização em ondas e os requisitos não funcionais |

---

## 2. BACKLOG DO PRODUTO REFINADO

> Esta tabela consolida todas as histórias de usuário do MVP, organizadas por funcionalidade. As funcionalidades FN-01 a FN-10 correspondem, na mesma ordem, às funcionalidades F1 a F10 do backlog da Etapa 1, o que mantém a rastreabilidade.

### 2.1 Legenda de prioridade da tabela

- **CRÍTICA**: Essencial para MVP; sem ela o produto não funciona  
- **ALTA**: Muito importante; afeta experiência do usuário ou negócio significativamente  
- **MÉDIA**: Importante; agrega valor complementar  
- **BAIXA**: Implementar se houver tempo no sprint

### 2.2. Tabela Consolidada

| ID | Funcionalidade | História de Usuário (Connextra) | Prioridade | Estimativa | Status |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **HU-001** | FN-01 | Como Carlos, gestor de manutenção, eu quero cadastrar um equipamento informando código, nome, tipo, localização, data de aquisição e situação, para que todos os equipamentos fiquem registrados em um único lugar. | CRÍTICA | 5 | Não iniciado |
| **HU-002** | FN-01 | Como Carlos, gestor de manutenção, eu quero consultar a lista de equipamentos com busca por nome ou código e filtros por tipo, localização e situação, para encontrar rapidamente o equipamento de que preciso. | ALTA | 3 | Não iniciado |
| **HU-003** | FN-01 | Como Carlos, gestor de manutenção, eu quero editar os dados de um equipamento, inclusive sua situação (ativo, em manutenção ou desativado), para que o cadastro reflita sempre a realidade da empresa. | MÉDIA | 3 | Não iniciado |
| **HU-004** | FN-02 | Como Ana, operadora de equipamentos, eu quero abrir uma solicitação de manutenção informando o equipamento, a descrição do problema e a urgência, para que o problema seja comunicado de forma registrada e não se perca como um aviso verbal. | CRÍTICA | 5 | Não iniciado |
| **HU-005** | FN-02 | Como Ana, operadora de equipamentos, eu quero ver a lista das solicitações que abri com o status de cada uma, para saber se o problema foi visto e se já foi resolvido. | ALTA | 3 | Não iniciado |
| **HU-006** | FN-02 | Como Ana, operadora de equipamentos, eu quero cancelar uma solicitação que abri por engano enquanto ela ainda não foi atribuída a um técnico, para que o gestor não perca tempo com chamados indevidos. | BAIXA | 2 | Não iniciado |
| **HU-007** | FN-03 | Como Carlos, gestor de manutenção, eu quero agendar uma manutenção preventiva definindo o equipamento, a data e a periodicidade de repetição, para que as revisões sejam planejadas com antecedência e as quebras sejam evitadas. | CRÍTICA | 5 | Não iniciado |
| **HU-008** | FN-03 | Como Carlos, gestor de manutenção, eu quero consultar as manutenções preventivas agendadas em ordem de data, com filtro por equipamento e por período, para ter uma visão clara do que precisa ser feito nas próximas semanas. | ALTA | 3 | Não iniciado |
| **HU-009** | FN-03 | Como Carlos, gestor de manutenção, eu quero reagendar uma ocorrência ou cancelar a periodicidade de uma manutenção preventiva, para que o planejamento acompanhe mudanças na rotina da empresa. | MÉDIA | 3 | Não iniciado |
| **HU-010** | FN-04 | Como Marcos, técnico de manutenção, eu quero consultar o histórico de manutenções de um equipamento, para saber o que já foi feito antes de atender um chamado. | ALTA | 3 | Não iniciado |
| **HU-011** | FN-04 | Como Marcos, técnico de manutenção, eu quero filtrar o histórico por período e por tipo de serviço (corretiva ou preventiva), para encontrar rapidamente o registro de que preciso. | MÉDIA | 3 | Não iniciado |
| **HU-012** | FN-04 | Como Marcos, técnico de manutenção, eu quero abrir um registro do histórico e ver a descrição do serviço, as peças usadas, o custo e o tempo gasto, para entender o que foi feito em atendimentos anteriores. | BAIXA | 2 | Não iniciado |
| **HU-013** | FN-05 | Como Carlos, gestor de manutenção, eu quero definir com quantos dias de antecedência quero ser avisado sobre uma manutenção preventiva, para que os avisos cheguem a tempo de eu agir. | MÉDIA | 3 | Não iniciado |
| **HU-014** | FN-05 | Como Carlos, gestor de manutenção, eu quero ser avisado quando uma manutenção preventiva estiver próxima da data agendada, para agir a tempo e evitar que a revisão seja esquecida. | ALTA | 5 | Não iniciado |
| **HU-015** | FN-05 | Como Carlos, gestor de manutenção, eu quero ser avisado quando uma manutenção preventiva passar da data sem ter sido realizada, para tratar rapidamente os atrasos antes que o equipamento falhe. | ALTA | 3 | Não iniciado |
| **HU-016** | FN-06 | Como Carlos, gestor de manutenção, eu quero gerar o relatório de custos de manutenção de um equipamento em um período, para saber quanto cada equipamento custa e justificar os gastos. | ALTA | 5 | Não iniciado |
| **HU-017** | FN-06 | Como Carlos, gestor de manutenção, eu quero ver o custo de manutenção de todos os equipamentos em um período, do maior para o menor, para identificar onde estão concentrados os gastos. | MÉDIA | 3 | Não iniciado |
| **HU-018** | FN-06 | Como Carlos, gestor de manutenção, eu quero exportar o relatório de custos em arquivo CSV, para prestar contas à diretoria e analisar os dados em outras ferramentas. | BAIXA | 3 | Não iniciado |
| **HU-019** | FN-07 | Como Carlos, gestor de manutenção, eu quero gerar um ranking com o número de falhas de cada equipamento em um período, para identificar os equipamentos que mais quebram. | MÉDIA | 5 | Não iniciado |
| **HU-020** | FN-07 | Como Carlos, gestor de manutenção, eu quero definir um limite de falhas por período e ver destacados os equipamentos que o ultrapassam, para identificar candidatos à troca ou à revisão mais profunda. | BAIXA | 3 | Não iniciado |
| **HU-021** | FN-07 | Como Carlos, gestor de manutenção, eu quero ver um gráfico mensal do número de falhas de um equipamento, para perceber se a situação do equipamento está piorando ou melhorando. | BAIXA | 5 | Não iniciado |
| **HU-022** | FN-08 | Como Carlos, gestor de manutenção, eu quero atribuir um chamado a um técnico definindo o prazo de atendimento, para que todo chamado tenha um responsável e uma data limite. | ALTA | 5 | Não iniciado |
| **HU-023** | FN-08 | Como Marcos, técnico de manutenção, eu quero ver os chamados atribuídos a mim e iniciar o atendimento de cada um, para saber quais chamados são meus e avisar o gestor de que já comecei. | ALTA | 3 | Não iniciado |
| **HU-024** | FN-08 | Como Carlos, gestor de manutenção, eu quero acompanhar os chamados em um painel com filtros por status e por técnico responsável, para saber o andamento de cada chamado e cobrar os que estão atrasados. | MÉDIA | 3 | Não iniciado |
| **HU-025** | FN-09 | Como Marcos, técnico de manutenção, eu quero registrar a execução de um chamado corretivo informando a descrição do serviço, o custo e o tempo gasto, para que o trabalho fique registrado sem que eu precise refazer anotações em papel. | CRÍTICA | 5 | Não iniciado |
| **HU-026** | FN-09 | Como Marcos, técnico de manutenção, eu quero informar as peças utilizadas e suas quantidades ao registrar a execução, para que o consumo de peças fique registrado junto com o serviço. | MÉDIA | 3 | Não iniciado |
| **HU-027** | FN-09 | Como Marcos, técnico de manutenção, eu quero registrar a execução de uma manutenção preventiva agendada, para que ela conste como realizada e entre no histórico do equipamento. | ALTA | 3 | Não iniciado |
| **HU-028** | FN-10 | Como um usuário cadastrado, eu quero entrar no sistema com meu e-mail e minha senha, para acessar as funcionalidades disponíveis para o meu perfil. | CRÍTICA | 5 | Não iniciado |
| **HU-029** | FN-10 | Como Carlos, gestor de manutenção, eu quero cadastrar usuários informando nome, e-mail, senha inicial e perfil (gestor, técnico ou operador), para que cada pessoa da empresa tenha o acesso adequado à sua função. | CRÍTICA | 5 | Não iniciado |
| **HU-030** | FN-10 | Como Carlos, gestor de manutenção, eu quero que cada perfil acesse apenas as funcionalidades permitidas para ele, para que as informações de manutenção não sejam vistas nem alteradas por quem não deve. | ALTA | 5 | Não iniciado |

> **Resumo:** 30 histórias de usuário e 112 pontos estimados, distribuídos em 10 funcionalidades. Nenhuma história passou de 5 pontos, portanto nenhuma precisou de decomposição adicional.

---

## 2.3. ESPECIFICAÇÃO DETALHADA DAS HISTÓRIAS DE USUÁRIO

### FN-01: Gestão de Equipamentos

> **Valor de Negócio:** O cadastro de equipamentos é a base de todo o ManuTec: solicitações, agendamentos, histórico, alertas e relatórios só fazem sentido se cada equipamento estiver registrado de forma confiável. Ele substitui as planilhas e os papéis espalhados por uma lista única e consultável.

> **Origem:** funcionalidade F1 do backlog da Etapa 1.

#### HU-001: Cadastrar equipamento

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero cadastrar um equipamento informando código, nome, tipo, localização, data de aquisição e situação,
para que todos os equipamentos fiquem registrados em um único lugar.
```

**Dependências:**

- [x] Nenhuma (história independente)  
- [ ] Depende de: [HU-XXX]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cadastrar equipamento

  Cenário 1: Gestor cadastra equipamento com dados válidos
    Dado que o gestor está na tela "Novo equipamento"
    E o código "PAT-0001" não está registrado no sistema
    Quando o gestor preenche os campos:
      | Campo | Valor |
      | Código | PAT-0001 |
      | Nome | Torno Mecânico 01 |
      | Tipo | Torno |
      | Localização | Galpão A |
      | Data de aquisição | 15/03/2022 |
      | Situação | Ativo |
    E clica no botão "Salvar"
    Então o sistema cria o equipamento
    E exibe a mensagem de sucesso: "Equipamento cadastrado com sucesso!"
    E o equipamento passa a aparecer na lista de equipamentos

  Cenário 2: Gestor deixa campo obrigatório em branco [Validação]
    Dado que o gestor está na tela "Novo equipamento"
    Quando preenche todos os campos, exceto o campo "Nome"
    E clica no botão "Salvar"
    Então o sistema exibe a mensagem de erro: "Preencha todos os campos obrigatórios"
    E destaca o campo "Nome"
    E não cria o equipamento

  Cenário 3: Gestor informa um código já utilizado [Exceção]
    Dado que já existe um equipamento com o código "PAT-0001"
    Quando o gestor tenta cadastrar outro equipamento com o código "PAT-0001"
    Então o sistema exibe a mensagem de erro: "Já existe um equipamento com este código"
    E não cria o novo equipamento
    E mantém o gestor no formulário com os dados preenchidos

  Cenário 4: Gestor informa data de aquisição futura [Validação]
    Dado que o gestor está na tela "Novo equipamento"
    Quando informa uma data de aquisição posterior à data de hoje
    E clica no botão "Salvar"
    Então o sistema exibe a mensagem de erro: "A data de aquisição não pode ser futura"
    E não cria o equipamento
```

---

#### HU-002: Consultar e filtrar equipamentos

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero consultar a lista de equipamentos com busca por nome ou código e filtros por tipo, localização e situação,
para encontrar rapidamente o equipamento de que preciso.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-001]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Consultar e filtrar equipamentos

  Cenário 1: Gestor filtra equipamentos por tipo
    Dado que existem 3 equipamentos do tipo "Compressor" e 5 de outros tipos cadastrados
    Quando o gestor seleciona o filtro de tipo "Compressor"
    Então o sistema exibe apenas os 3 equipamentos do tipo "Compressor"
    E mostra para cada um: código, nome, localização e situação

  Cenário 2: Busca não retorna resultados [Exceção]
    Dado que não existe nenhum equipamento com o nome "Empilhadeira"
    Quando o gestor busca por "Empilhadeira"
    Então o sistema exibe a mensagem: "Nenhum equipamento encontrado"
    E mantém os campos de busca e filtros disponíveis para uma nova consulta

  Cenário 3: Gestor abre os detalhes de um equipamento
    Dado que o gestor está na lista de equipamentos
    Quando clica no equipamento "Torno Mecânico 01"
    Então o sistema exibe tipo, localização, data de aquisição e situação do equipamento
    E exibe o acesso ao histórico de manutenções do equipamento
```

---

#### HU-003: Editar dados e situação do equipamento

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero editar os dados de um equipamento, inclusive sua situação (ativo, em manutenção ou desativado),
para que o cadastro reflita sempre a realidade da empresa.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-001]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Editar dados e situação do equipamento

  Cenário 1: Gestor altera a localização do equipamento
    Dado que o equipamento "Torno Mecânico 01" está cadastrado com localização "Galpão A"
    Quando o gestor altera a localização para "Galpão B"
    E clica no botão "Salvar"
    Então o sistema atualiza o equipamento
    E exibe a mensagem de sucesso: "Equipamento atualizado com sucesso!"
    E a lista passa a mostrar a localização "Galpão B"

  Cenário 2: Gestor apaga um campo obrigatório na edição [Validação]
    Dado que o gestor está editando o equipamento "Torno Mecânico 01"
    Quando apaga o conteúdo do campo "Tipo"
    E clica no botão "Salvar"
    Então o sistema exibe a mensagem de erro: "Preencha todos os campos obrigatórios"
    E mantém os dados anteriores do equipamento

  Cenário 3: Gestor desativa um equipamento
    Dado que o equipamento "Torno Mecânico 01" está com situação "Ativo"
    Quando o gestor altera a situação para "Desativado"
    E confirma a alteração
    Então o sistema atualiza a situação do equipamento
    E o equipamento continua consultável na lista e no histórico, marcado como "Desativado"
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-gestao-de-equipamentos.png`  
> **Telas a representar:** Lista de equipamentos com busca e filtros; Formulário de novo equipamento; Tela de detalhes e edição do equipamento.

![Wireframe - Gestão de Equipamentos](./img/wireframe-gestao-de-equipamentos.png)

---

### FN-02: Solicitação de Manutenção Corretiva

> **Valor de Negócio:** É a porta de entrada das manutenções corretivas. Dá ao operador um caminho simples e formal para comunicar problemas, no lugar do aviso verbal que se perde, e permite que ele acompanhe o andamento do chamado até a resolução.

> **Origem:** funcionalidade F2 do backlog da Etapa 1.

#### HU-004: Abrir solicitação de manutenção

**Descrição (Padrão Connextra):**

```
Como Ana, operadora de equipamentos,
eu quero abrir uma solicitação de manutenção informando o equipamento, a descrição do problema e a urgência,
para que o problema seja comunicado de forma registrada e não se perca como um aviso verbal.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-001]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Abrir solicitação de manutenção

  Cenário 1: Operadora abre solicitação com dados válidos
    Dado que a operadora está na tela "Nova solicitação"
    Quando preenche os campos:
      | Campo | Valor |
      | Equipamento | Torno Mecânico 01 |
      | Descrição | Ruído forte ao ligar |
      | Urgência | Alta |
    E clica no botão "Enviar solicitação"
    Então o sistema cria a solicitação com status "Aberto"
    E exibe a mensagem de sucesso: "Solicitação #123 aberta com sucesso!"
    E a solicitação fica disponível para o gestor

  Cenário 2: Operadora não seleciona o equipamento [Validação]
    Dado que a operadora está na tela "Nova solicitação"
    Quando preenche a descrição e a urgência, mas não seleciona o equipamento
    E clica no botão "Enviar solicitação"
    Então o sistema exibe a mensagem de erro: "Selecione o equipamento"
    E não cria a solicitação

  Cenário 3: Operadora deixa a descrição em branco [Validação]
    Dado que a operadora está na tela "Nova solicitação"
    Quando seleciona o equipamento e a urgência, mas deixa a descrição em branco
    E clica no botão "Enviar solicitação"
    Então o sistema exibe a mensagem de erro: "Descreva o problema encontrado"
    E não cria a solicitação

  Cenário 4: Usuário sem treinamento abre a solicitação rapidamente [Usabilidade]
    Dado que um usuário sem treinamento está na página inicial
    Quando abre uma solicitação de manutenção completa
    Então consegue concluir a tarefa em até 2 minutos
    E em no máximo 5 cliques
```

---

#### HU-005: Acompanhar minhas solicitações

**Descrição (Padrão Connextra):**

```
Como Ana, operadora de equipamentos,
eu quero ver a lista das solicitações que abri com o status de cada uma,
para saber se o problema foi visto e se já foi resolvido.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-004]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Acompanhar minhas solicitações

  Cenário 1: Operadora visualiza suas solicitações com status
    Dado que a operadora abriu duas solicitações, uma "Aberto" e outra "Concluído"
    Quando acessa a tela "Minhas solicitações"
    Então o sistema lista as duas solicitações
    E mostra para cada uma: número, equipamento, urgência, data de abertura e status

  Cenário 2: Operadora ainda não abriu solicitações [Exceção]
    Dado que a operadora nunca abriu uma solicitação
    Quando acessa a tela "Minhas solicitações"
    Então o sistema exibe a mensagem: "Você ainda não abriu nenhuma solicitação"
    E exibe o atalho para "Nova solicitação"

  Cenário 3: Operadora vê apenas as próprias solicitações [Validação]
    Dado que existem solicitações abertas pela operadora Ana e por outro operador
    Quando Ana acessa a tela "Minhas solicitações"
    Então o sistema exibe somente as solicitações abertas por Ana
```

---

#### HU-006: Cancelar solicitação aberta por engano

**Descrição (Padrão Connextra):**

```
Como Ana, operadora de equipamentos,
eu quero cancelar uma solicitação que abri por engano enquanto ela ainda não foi atribuída a um técnico,
para que o gestor não perca tempo com chamados indevidos.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-004]

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** BAIXA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cancelar solicitação aberta por engano

  Cenário 1: Operadora cancela solicitação ainda aberta
    Dado que a solicitação #123 está com status "Aberto" e sem técnico responsável
    Quando a operadora clica em "Cancelar solicitação"
    E confirma o cancelamento
    Então o sistema altera o status da solicitação para "Cancelado"
    E exibe a mensagem: "Solicitação cancelada com sucesso"

  Cenário 2: Operadora tenta cancelar solicitação em andamento [Exceção]
    Dado que a solicitação #124 está com status "Em andamento"
    Quando a operadora tenta cancelar a solicitação
    Então o sistema exibe a mensagem de erro: "Solicitações em andamento não podem ser canceladas"
    E mantém o status "Em andamento"

  Cenário 3: Operadora desiste do cancelamento [Validação]
    Dado que a operadora clicou em "Cancelar solicitação" na solicitação #123
    Quando o sistema pede a confirmação e a operadora escolhe "Voltar"
    Então a solicitação continua com status "Aberto"
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-solicitacao-de-manutencao.png`  
> **Telas a representar:** Formulário de nova solicitação (equipamento, descrição e urgência); Lista de minhas solicitações com status; Confirmação de cancelamento de solicitação.

![Wireframe - Solicitação de Manutenção Corretiva](./img/wireframe-solicitacao-de-manutencao.png)

---

### FN-03: Manutenção Preventiva

> **Valor de Negócio:** Sustenta a manutenção preventiva, principal forma de reduzir quebras inesperadas e paradas. Planejar as revisões com data e periodicidade tira o controle do papel e da memória do gestor e evita datas perdidas.

> **Origem:** funcionalidade F3 do backlog da Etapa 1.

#### HU-007: Agendar manutenção preventiva

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero agendar uma manutenção preventiva definindo o equipamento, a data e a periodicidade de repetição,
para que as revisões sejam planejadas com antecedência e as quebras sejam evitadas.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-001]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Agendar manutenção preventiva

  Cenário 1: Gestor agenda preventiva com periodicidade mensal
    Dado que o equipamento "Compressor 02" está cadastrado
    Quando o gestor preenche os campos:
      | Campo | Valor |
      | Equipamento | Compressor 02 |
      | Data da primeira revisão | 10/02/2027 |
      | Periodicidade | Mensal |
    E clica no botão "Agendar"
    Então o sistema cria o agendamento
    E gera as ocorrências mensais dos próximos 12 meses a partir de 10/02/2027
    E exibe a mensagem de sucesso: "Manutenção preventiva agendada com sucesso!"

  Cenário 2: Gestor informa data anterior a hoje [Validação]
    Dado que o gestor está na tela "Novo agendamento"
    Quando informa uma data anterior à data de hoje
    E clica no botão "Agendar"
    Então o sistema exibe a mensagem de erro: "A data do agendamento não pode ser anterior a hoje"
    E não cria o agendamento

  Cenário 3: Gestor deixa campos obrigatórios em branco [Validação]
    Dado que o gestor está na tela "Novo agendamento"
    Quando não seleciona o equipamento nem a periodicidade
    E clica no botão "Agendar"
    Então o sistema exibe a mensagem de erro: "Preencha todos os campos obrigatórios"
    E não cria o agendamento
```

---

#### HU-008: Consultar agenda de preventivas

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero consultar as manutenções preventivas agendadas em ordem de data, com filtro por equipamento e por período,
para ter uma visão clara do que precisa ser feito nas próximas semanas.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-007]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Consultar agenda de preventivas

  Cenário 1: Gestor consulta a agenda em ordem de data
    Dado que existem 3 preventivas agendadas para datas diferentes
    Quando o gestor acessa a tela "Agenda de preventivas"
    Então o sistema lista as preventivas da mais próxima para a mais distante
    E mostra para cada uma: equipamento, data e periodicidade

  Cenário 2: Gestor filtra a agenda por equipamento
    Dado que existem preventivas agendadas para "Compressor 02" e para outros equipamentos
    Quando o gestor filtra pelo equipamento "Compressor 02"
    Então o sistema exibe apenas as preventivas de "Compressor 02"

  Cenário 3: Não há preventivas no período filtrado [Exceção]
    Dado que não existem preventivas agendadas entre 01/03/2027 e 31/03/2027
    Quando o gestor filtra a agenda por esse período
    Então o sistema exibe a mensagem: "Nenhuma manutenção preventiva agendada no período"
```

---

#### HU-009: Reagendar ou cancelar preventiva

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero reagendar uma ocorrência ou cancelar a periodicidade de uma manutenção preventiva,
para que o planejamento acompanhe mudanças na rotina da empresa.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-007]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Reagendar ou cancelar preventiva

  Cenário 1: Gestor reagenda uma única ocorrência
    Dado que existe uma preventiva mensal de "Compressor 02" com ocorrência em 10/02/2027
    Quando o gestor altera a data dessa ocorrência para 15/02/2027
    E confirma a alteração
    Então o sistema atualiza somente essa ocorrência
    E mantém as demais ocorrências nas datas originais

  Cenário 2: Gestor cancela a periodicidade [Exceção]
    Dado que existe uma preventiva mensal de "Compressor 02" com ocorrências futuras
    Quando o gestor cancela o agendamento
    E confirma o cancelamento
    Então o sistema remove as ocorrências futuras
    E mantém no histórico as ocorrências já realizadas

  Cenário 3: Gestor reagenda para data passada [Validação]
    Dado que o gestor está reagendando uma ocorrência
    Quando informa uma data anterior à data de hoje
    Então o sistema exibe a mensagem de erro: "A data do agendamento não pode ser anterior a hoje"
    E mantém a data original
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-manutencao-preventiva.png`  
> **Telas a representar:** Formulário de novo agendamento preventivo (equipamento, data e periodicidade); Agenda de preventivas em lista, com filtros; Edição e cancelamento de agendamento.

![Wireframe - Manutenção Preventiva](./img/wireframe-manutencao-preventiva.png)

---

### FN-04: Histórico de Manutenções

> **Valor de Negócio:** Poupa tempo do técnico antes de cada atendimento e melhora o diagnóstico, pois tudo o que já foi feito no equipamento fica à mão, inclusive pelo celular.

> **Origem:** funcionalidade F4 do backlog da Etapa 1.

#### HU-010: Consultar histórico de um equipamento

**Descrição (Padrão Connextra):**

```
Como Marcos, técnico de manutenção,
eu quero consultar o histórico de manutenções de um equipamento,
para saber o que já foi feito antes de atender um chamado.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-025]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Consultar histórico de um equipamento

  Cenário 1: Técnico consulta o histórico do equipamento
    Dado que o equipamento "Compressor 02" possui manutenções registradas
    Quando o técnico abre o histórico do equipamento
    Então o sistema lista os registros do mais recente para o mais antigo
    E mostra para cada um: data, tipo de serviço, técnico responsável e descrição

  Cenário 2: Equipamento sem manutenções registradas [Exceção]
    Dado que o equipamento "Prensa 01" não possui manutenções registradas
    Quando o técnico abre o histórico do equipamento
    Então o sistema exibe a mensagem: "Este equipamento ainda não possui manutenções registradas"

  Cenário 3: Histórico extenso é exibido no tempo esperado [Desempenho]
    Dado que o equipamento possui 5.000 registros de manutenção
    Quando o técnico abre o histórico do equipamento
    Então o sistema exibe a primeira página de resultados em até 3 segundos
```

---

#### HU-011: Filtrar histórico por período e tipo de serviço

**Descrição (Padrão Connextra):**

```
Como Marcos, técnico de manutenção,
eu quero filtrar o histórico por período e por tipo de serviço (corretiva ou preventiva),
para encontrar rapidamente o registro de que preciso.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-010]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Filtrar histórico por período e tipo de serviço

  Cenário 1: Técnico filtra por período
    Dado que o histórico do equipamento possui registros em janeiro e em março
    Quando o técnico filtra o período de 01/01 a 31/01
    Então o sistema exibe apenas os registros de janeiro

  Cenário 2: Técnico filtra por tipo de serviço
    Dado que o histórico possui manutenções corretivas e preventivas
    Quando o técnico filtra pelo tipo "Corretiva"
    Então o sistema exibe apenas as manutenções corretivas

  Cenário 3: Técnico informa período inválido [Validação]
    Dado que o técnico está aplicando um filtro de período
    Quando informa uma data inicial posterior à data final
    Então o sistema exibe a mensagem de erro: "A data inicial não pode ser posterior à data final"
    E não altera a lista exibida
```

---

#### HU-012: Ver detalhes de um registro do histórico

**Descrição (Padrão Connextra):**

```
Como Marcos, técnico de manutenção,
eu quero abrir um registro do histórico e ver a descrição do serviço, as peças usadas, o custo e o tempo gasto,
para entender o que foi feito em atendimentos anteriores.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-010]

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** BAIXA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Ver detalhes de um registro do histórico

  Cenário 1: Técnico abre os detalhes de um registro
    Dado que o técnico está no histórico do equipamento
    Quando clica em um registro de manutenção
    Então o sistema exibe a descrição, as peças utilizadas, o custo e o tempo gasto
    E exibe o técnico que executou o serviço

  Cenário 2: Registro sem peças utilizadas [Exceção]
    Dado que um registro foi salvo sem peças utilizadas
    Quando o técnico abre os detalhes desse registro
    Então o sistema exibe no campo de peças: "Nenhuma peça utilizada"

  Cenário 3: Técnico consulta o registro pelo celular [Usabilidade]
    Dado que o técnico acessa o sistema pelo navegador do celular
    Quando abre os detalhes de um registro
    Então o sistema exibe todas as informações sem rolagem horizontal
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-historico-de-manutencoes.png`  
> **Telas a representar:** Histórico do equipamento em lista (versão celular); Filtros por período e tipo de serviço; Detalhe de um registro do histórico.

![Wireframe - Histórico de Manutenções](./img/wireframe-historico-de-manutencoes.png)

---

### FN-05: Alertas de Manutenção

> **Valor de Negócio:** É o principal diferencial frente às planilhas: avisa a tempo sobre revisões próximas do vencimento ou atrasadas, para que o gestor aja antes da falha em vez de descobrir o atraso depois dela.

> **Origem:** funcionalidade F5 do backlog da Etapa 1.

#### HU-013: Configurar antecedência dos alertas

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero definir com quantos dias de antecedência quero ser avisado sobre uma manutenção preventiva,
para que os avisos cheguem a tempo de eu agir.
```

**Dependências:**

- [x] Nenhuma (história independente)  
- [ ] Depende de: [HU-XXX]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Configurar antecedência dos alertas

  Cenário 1: Gestor define a antecedência dos alertas
    Dado que o gestor está na tela "Configurações de alertas"
    Quando informa a antecedência de 7 dias
    E clica no botão "Salvar"
    Então o sistema salva a configuração
    E exibe a mensagem de sucesso: "Configuração salva com sucesso!"

  Cenário 2: Gestor informa valor fora do intervalo permitido [Validação]
    Dado que o gestor está na tela "Configurações de alertas"
    Quando informa a antecedência de 31 dias
    E clica no botão "Salvar"
    Então o sistema exibe a mensagem de erro: "Informe um valor entre 1 e 30 dias"
    E mantém a configuração anterior

  Cenário 3: Nova antecedência vale para os próximos alertas
    Dado que a antecedência configurada era de 7 dias
    Quando o gestor altera a antecedência para 10 dias
    Então os alertas passam a ser gerados com 10 dias de antecedência
    E os alertas já gerados não são alterados
```

---

#### HU-014: Receber alertas de manutenções próximas do vencimento

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero ser avisado quando uma manutenção preventiva estiver próxima da data agendada,
para agir a tempo e evitar que a revisão seja esquecida.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-007], [HU-013]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Receber alertas de manutenções próximas do vencimento

  Cenário 1: Sistema gera alerta dentro da antecedência configurada
    Dado que a antecedência configurada é de 7 dias
    E existe uma preventiva do "Compressor 02" agendada para daqui a 5 dias
    Quando a rotina de verificação de alertas é executada
    Então o sistema gera o alerta: "Manutenção preventiva do Compressor 02 vence em 5 dias"
    E disponibiliza o alerta na central de alertas do gestor em até 5 minutos

  Cenário 2: Sistema não gera alerta fora da antecedência
    Dado que a antecedência configurada é de 7 dias
    E existe uma preventiva agendada para daqui a 20 dias
    Quando a rotina de verificação de alertas é executada
    Então o sistema não gera alerta para essa preventiva

  Cenário 3: Sistema não duplica o alerta da mesma ocorrência [Exceção]
    Dado que já existe um alerta para a preventiva do "Compressor 02" agendada para daqui a 5 dias
    Quando a rotina de verificação de alertas é executada novamente
    Então o sistema não gera um segundo alerta para a mesma ocorrência
```

---

#### HU-015: Receber alertas de manutenções atrasadas

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero ser avisado quando uma manutenção preventiva passar da data sem ter sido realizada,
para tratar rapidamente os atrasos antes que o equipamento falhe.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-014], [HU-025]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Receber alertas de manutenções atrasadas

  Cenário 1: Sistema gera alerta de manutenção atrasada
    Dado que existe uma preventiva do "Compressor 02" com data anterior a hoje
    E não há execução registrada para essa ocorrência
    Quando a rotina de verificação de alertas é executada
    Então o sistema gera o alerta: "Manutenção preventiva do Compressor 02 está atrasada"
    E o alerta aparece destacado na central de alertas

  Cenário 2: Preventiva já realizada não gera alerta [Exceção]
    Dado que existe uma preventiva com data anterior a hoje
    E a execução dessa ocorrência já foi registrada
    Quando a rotina de verificação de alertas é executada
    Então o sistema não gera alerta de atraso para essa ocorrência

  Cenário 3: Alerta de atraso deixa de aparecer após a execução
    Dado que existe um alerta de atraso para a preventiva do "Compressor 02"
    Quando o técnico registra a execução dessa preventiva
    Então o sistema remove o alerta de atraso da central de alertas
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-alertas-de-manutencao.png`  
> **Telas a representar:** Central de alertas (próximos do vencimento e atrasados); Configuração da antecedência dos alertas.

![Wireframe - Alertas de Manutenção](./img/wireframe-alertas-de-manutencao.png)

---

### FN-06: Relatório de Custos de Manutenção

> **Valor de Negócio:** Permite controlar e justificar os gastos com manutenção perante a diretoria e apoia decisões de reparo, troca ou renegociação com base em dados e não em estimativas.

> **Origem:** funcionalidade F6 do backlog da Etapa 1.

#### HU-016: Gerar relatório de custos por equipamento

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero gerar o relatório de custos de manutenção de um equipamento em um período,
para saber quanto cada equipamento custa e justificar os gastos.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-025]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Gerar relatório de custos por equipamento

  Cenário 1: Gestor gera relatório de custos de um equipamento
    Dado que o "Compressor 02" teve duas manutenções no período, de R$ 350,00 e R$ 150,00
    Quando o gestor gera o relatório de custos do "Compressor 02" de 01/01 a 31/03
    Então o sistema exibe o custo total de R$ 500,00
    E lista cada manutenção com data, tipo de serviço e custo

  Cenário 2: Período sem custos registrados [Exceção]
    Dado que o "Compressor 02" não teve custos registrados no período
    Quando o gestor gera o relatório desse período
    Então o sistema exibe a mensagem: "Não há custos registrados para o período selecionado"

  Cenário 3: Gestor informa período inválido [Validação]
    Dado que o gestor está na tela de relatório de custos
    Quando informa uma data inicial posterior à data final
    E clica no botão "Gerar relatório"
    Então o sistema exibe a mensagem de erro: "A data inicial não pode ser posterior à data final"
    E não gera o relatório
```

---

#### HU-017: Consultar custos consolidados por período

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero ver o custo de manutenção de todos os equipamentos em um período, do maior para o menor,
para identificar onde estão concentrados os gastos.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-025]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Consultar custos consolidados por período

  Cenário 1: Gestor consulta o consolidado ordenado por custo
    Dado que existem custos registrados para 3 equipamentos no período
    Quando o gestor gera o relatório consolidado do período
    Então o sistema lista os equipamentos do maior para o menor custo
    E exibe o total geral do período

  Cenário 2: Total geral confere com a soma dos equipamentos
    Dado que os equipamentos A, B e C tiveram custos de R$ 200,00, R$ 100,00 e R$ 50,00 no período
    Quando o gestor gera o relatório consolidado
    Então o total geral exibido é de R$ 350,00

  Cenário 3: Nenhum custo no período [Exceção]
    Dado que nenhum equipamento teve custos registrados no período
    Quando o gestor gera o relatório consolidado
    Então o sistema exibe a mensagem: "Não há custos registrados para o período selecionado"
```

---

#### HU-018: Exportar relatório de custos

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero exportar o relatório de custos em arquivo CSV,
para prestar contas à diretoria e analisar os dados em outras ferramentas.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-016]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** BAIXA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Exportar relatório de custos

  Cenário 1: Gestor exporta o relatório em CSV
    Dado que o gestor gerou um relatório de custos com 4 linhas
    Quando clica no botão "Exportar CSV"
    Então o sistema baixa um arquivo CSV com cabeçalho e as 4 linhas do relatório
    E os valores de custo aparecem com duas casas decimais

  Cenário 2: Relatório vazio não pode ser exportado [Exceção]
    Dado que o relatório gerado não possui registros
    Quando o gestor visualiza a tela do relatório
    Então o botão "Exportar CSV" aparece desabilitado

  Cenário 3: Exportação respeita os filtros aplicados
    Dado que o gestor gerou o relatório filtrado pelo equipamento "Compressor 02"
    Quando exporta o relatório
    Então o arquivo contém apenas os registros do "Compressor 02"
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-relatorio-de-custos.png`  
> **Telas a representar:** Filtros do relatório (equipamento e período); Relatório de custos por equipamento; Relatório consolidado com total geral e botão de exportação.

![Wireframe - Relatório de Custos de Manutenção](./img/wireframe-relatorio-de-custos.png)

---

### FN-07: Relatório de Frequência de Falhas

> **Valor de Negócio:** Mostra quais equipamentos mais falham, ajudando o gestor a decidir entre continuar reparando ou substituir. Nesta versão, falha é toda manutenção corretiva concluída; essa definição ainda deve ser validada com o gestor, por isso as histórias são pequenas e negociáveis.

> **Origem:** funcionalidade F7 do backlog da Etapa 1.

#### HU-019: Gerar relatório de frequência de falhas por equipamento

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero gerar um ranking com o número de falhas de cada equipamento em um período,
para identificar os equipamentos que mais quebram.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-025]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Gerar relatório de frequência de falhas por equipamento

  Cenário 1: Gestor gera o ranking de falhas do período
    Dado que, no período, o equipamento A teve 4 corretivas concluídas e o equipamento B teve 1
    Quando o gestor gera o relatório de falhas do período
    Então o sistema lista A com 4 falhas e B com 1 falha
    E ordena os equipamentos do maior para o menor número de falhas

  Cenário 2: Período sem falhas [Exceção]
    Dado que nenhuma corretiva foi concluída no período
    Quando o gestor gera o relatório de falhas
    Então o sistema exibe a mensagem: "Nenhuma falha registrada no período selecionado"

  Cenário 3: Gestor não informa o período [Validação]
    Dado que o gestor está na tela de relatório de falhas
    Quando clica em "Gerar relatório" sem informar o período
    Então o sistema exibe a mensagem de erro: "Informe o período do relatório"
    E não gera o relatório
```

---

#### HU-020: Destacar equipamentos com falhas recorrentes

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero definir um limite de falhas por período e ver destacados os equipamentos que o ultrapassam,
para identificar candidatos à troca ou à revisão mais profunda.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-019]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** BAIXA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Destacar equipamentos com falhas recorrentes

  Cenário 1: Equipamento acima do limite é destacado
    Dado que o limite de falhas está definido em 3
    E o equipamento A teve 4 falhas no período
    Quando o gestor gera o relatório de falhas
    Então o sistema destaca o equipamento A como "Falhas recorrentes"

  Cenário 2: Equipamento abaixo do limite não é destacado
    Dado que o limite de falhas está definido em 3
    E o equipamento B teve 2 falhas no período
    Quando o gestor gera o relatório de falhas
    Então o sistema não destaca o equipamento B

  Cenário 3: Gestor informa limite inválido [Validação]
    Dado que o gestor está configurando o limite de falhas
    Quando informa o valor 0
    E clica no botão "Salvar"
    Então o sistema exibe a mensagem de erro: "Informe um número inteiro maior ou igual a 1"
    E mantém o limite anterior
```

---

#### HU-021: Ver evolução das falhas ao longo do tempo

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero ver um gráfico mensal do número de falhas de um equipamento,
para perceber se a situação do equipamento está piorando ou melhorando.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-019]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** BAIXA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Ver evolução das falhas ao longo do tempo

  Cenário 1: Gestor visualiza o gráfico mensal de um equipamento
    Dado que o equipamento A teve 2 falhas em janeiro e 3 falhas em fevereiro
    Quando o gestor seleciona o equipamento A e o período de janeiro a fevereiro
    Então o sistema exibe um gráfico com 2 falhas em janeiro e 3 falhas em fevereiro

  Cenário 2: Equipamento sem falhas no período [Exceção]
    Dado que o equipamento B não teve falhas no período
    Quando o gestor seleciona o equipamento B
    Então o sistema exibe a mensagem: "Nenhuma falha registrada no período selecionado"

  Cenário 3: Gestor não seleciona equipamento [Validação]
    Dado que o gestor está na tela do gráfico de falhas
    Quando tenta gerar o gráfico sem selecionar um equipamento
    Então o sistema exibe a mensagem de erro: "Selecione um equipamento"
    E não exibe o gráfico
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-relatorio-de-falhas.png`  
> **Telas a representar:** Relatório de falhas por equipamento (ranking); Destaque de equipamentos acima do limite; Gráfico de falhas por mês.

![Wireframe - Relatório de Frequência de Falhas](./img/wireframe-relatorio-de-falhas.png)

---

### FN-08: Atribuição e Acompanhamento de Chamados

> **Valor de Negócio:** Garante que todo chamado tenha responsável e prazo e que o gestor saiba o andamento de cada um, organizando o trabalho da equipe técnica e acabando com a distribuição desorganizada de demandas.

> **Origem:** funcionalidade F8 do backlog da Etapa 1.

#### HU-022: Atribuir chamado a um técnico

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero atribuir um chamado a um técnico definindo o prazo de atendimento,
para que todo chamado tenha um responsável e uma data limite.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-004]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Atribuir chamado a um técnico

  Cenário 1: Gestor atribui chamado a um técnico
    Dado que o chamado #123 está com status "Aberto"
    Quando o gestor seleciona o técnico "Marcos" e o prazo de atendimento
    E clica no botão "Atribuir"
    Então o sistema registra "Marcos" como responsável pelo chamado
    E registra o prazo informado
    E exibe a mensagem de sucesso: "Chamado atribuído com sucesso!"

  Cenário 2: Gestor informa prazo anterior a hoje [Validação]
    Dado que o gestor está atribuindo o chamado #123
    Quando informa um prazo anterior à data de hoje
    E clica no botão "Atribuir"
    Então o sistema exibe a mensagem de erro: "O prazo não pode ser anterior a hoje"
    E não atribui o chamado

  Cenário 3: Gestor tenta reatribuir chamado concluído [Exceção]
    Dado que o chamado #120 está com status "Concluído"
    Quando o gestor tenta atribuí-lo a outro técnico
    Então o sistema exibe a mensagem de erro: "Chamados concluídos não podem ser reatribuídos"
    E mantém o responsável original
```

---

#### HU-023: Ver meus chamados e iniciar o atendimento

**Descrição (Padrão Connextra):**

```
Como Marcos, técnico de manutenção,
eu quero ver os chamados atribuídos a mim e iniciar o atendimento de cada um,
para saber quais chamados são meus e avisar o gestor de que já comecei.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-022]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Ver meus chamados e iniciar o atendimento

  Cenário 1: Técnico vê somente os chamados atribuídos a ele
    Dado que existem chamados atribuídos ao técnico Marcos e a outro técnico
    Quando Marcos acessa a tela "Meus chamados"
    Então o sistema lista apenas os chamados atribuídos a Marcos
    E ordena por urgência e depois por prazo

  Cenário 2: Técnico inicia o atendimento de um chamado
    Dado que o chamado #123 está atribuído a Marcos e com status "Aberto"
    Quando Marcos clica em "Iniciar atendimento"
    Então o sistema altera o status do chamado para "Em andamento"
    E registra a data e a hora de início

  Cenário 3: Técnico tenta iniciar chamado de outro técnico [Exceção]
    Dado que o chamado #125 está atribuído a outro técnico
    Quando Marcos tenta iniciar o atendimento desse chamado
    Então o sistema exibe a mensagem de erro: "Você não é o responsável por este chamado"
    E não altera o status do chamado
```

---

#### HU-024: Acompanhar painel de chamados

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero acompanhar os chamados em um painel com filtros por status e por técnico responsável,
para saber o andamento de cada chamado e cobrar os que estão atrasados.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-022]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Acompanhar painel de chamados

  Cenário 1: Gestor filtra os chamados por status
    Dado que existem chamados com status "Aberto", "Em andamento" e "Concluído"
    Quando o gestor filtra pelo status "Em andamento"
    Então o sistema exibe apenas os chamados "Em andamento"

  Cenário 2: Gestor filtra os chamados por técnico
    Dado que existem chamados atribuídos a técnicos diferentes
    Quando o gestor filtra pelo técnico "Marcos"
    Então o sistema exibe apenas os chamados atribuídos a Marcos

  Cenário 3: Chamado com prazo vencido aparece destacado
    Dado que o chamado #123 não está concluído e seu prazo é anterior a hoje
    Quando o gestor acessa o painel de chamados
    Então o sistema destaca o chamado #123 como "Prazo vencido"
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-atribuicao-de-chamados.png`  
> **Telas a representar:** Atribuição de chamado (técnico e prazo); Meus chamados do técnico (versão celular); Painel de chamados com filtros por status e responsável.

![Wireframe - Atribuição e Acompanhamento de Chamados](./img/wireframe-atribuicao-de-chamados.png)

---

### FN-09: Registro de Execução de Serviço

> **Valor de Negócio:** Alimenta o histórico, os alertas e os relatórios de custos e de falhas. Ao permitir que o técnico registre o serviço em poucos passos, direto do celular, elimina o retrabalho de refazer anotações em papel.

> **Origem:** funcionalidade F9 do backlog da Etapa 1.

#### HU-025: Registrar execução de serviço corretivo

**Descrição (Padrão Connextra):**

```
Como Marcos, técnico de manutenção,
eu quero registrar a execução de um chamado corretivo informando a descrição do serviço, o custo e o tempo gasto,
para que o trabalho fique registrado sem que eu precise refazer anotações em papel.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-004]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Registrar execução de serviço corretivo

  Cenário 1: Técnico registra a execução de um chamado
    Dado que o chamado #123 está com status "Em andamento" e atribuído a Marcos
    Quando Marcos preenche os campos:
      | Campo | Valor |
      | Descrição | Troca do rolamento do motor |
      | Custo | R$ 180,00 |
      | Tempo gasto | 2 horas |
    E clica no botão "Concluir serviço"
    Então o sistema salva o registro de execução
    E altera o status do chamado para "Concluído"
    E o registro passa a constar no histórico do equipamento

  Cenário 2: Técnico informa custo inválido [Validação]
    Dado que Marcos está registrando a execução do chamado #123
    Quando informa um custo negativo
    E clica no botão "Concluir serviço"
    Então o sistema exibe a mensagem de erro: "Informe um custo maior ou igual a zero"
    E não conclui o chamado

  Cenário 3: Técnico deixa a descrição em branco [Validação]
    Dado que Marcos está registrando a execução do chamado #123
    Quando deixa a descrição do serviço em branco
    E clica no botão "Concluir serviço"
    Então o sistema exibe a mensagem de erro: "Descreva o serviço realizado"
    E não conclui o chamado

  Cenário 4: Técnico tenta registrar execução em chamado já concluído [Exceção]
    Dado que o chamado #120 está com status "Concluído"
    Quando Marcos tenta registrar uma nova execução para esse chamado
    Então o sistema exibe a mensagem de erro: "Este chamado já foi concluído"
    E não cria um novo registro
```

---

#### HU-026: Informar peças utilizadas no serviço

**Descrição (Padrão Connextra):**

```
Como Marcos, técnico de manutenção,
eu quero informar as peças utilizadas e suas quantidades ao registrar a execução,
para que o consumo de peças fique registrado junto com o serviço.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-025]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Informar peças utilizadas no serviço

  Cenário 1: Técnico adiciona peças ao registro
    Dado que Marcos está registrando a execução do chamado #123
    Quando adiciona a peça "Rolamento 6204" com quantidade 1
    E adiciona a peça "Graxa" com quantidade 2
    Então o sistema exibe as duas peças na lista do registro
    E salva as peças junto com a execução ao concluir o serviço

  Cenário 2: Técnico remove uma peça adicionada por engano
    Dado que a peça "Graxa" foi adicionada ao registro
    Quando Marcos clica em "Remover" nessa peça
    Então o sistema retira a peça da lista do registro

  Cenário 3: Técnico informa quantidade inválida [Validação]
    Dado que Marcos está adicionando uma peça ao registro
    Quando informa a quantidade 0
    Então o sistema exibe a mensagem de erro: "A quantidade deve ser maior que zero"
    E não adiciona a peça à lista
```

---

#### HU-027: Registrar execução de manutenção preventiva

**Descrição (Padrão Connextra):**

```
Como Marcos, técnico de manutenção,
eu quero registrar a execução de uma manutenção preventiva agendada,
para que ela conste como realizada e entre no histórico do equipamento.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-007], [HU-025]

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Registrar execução de manutenção preventiva

  Cenário 1: Técnico registra a execução de uma preventiva
    Dado que existe uma preventiva do "Compressor 02" agendada para hoje
    Quando Marcos informa a descrição, o custo e o tempo gasto
    E clica no botão "Concluir serviço"
    Então o sistema marca a ocorrência como "Realizada"
    E o registro passa a constar no histórico do equipamento

  Cenário 2: Preventiva já realizada não pode ser registrada de novo [Exceção]
    Dado que a ocorrência de hoje da preventiva do "Compressor 02" já está "Realizada"
    Quando Marcos tenta registrar a execução novamente
    Então o sistema exibe a mensagem de erro: "Esta manutenção já foi registrada"
    E não cria um novo registro

  Cenário 3: Técnico registra a preventiva pelo celular [Usabilidade]
    Dado que Marcos acessa o sistema pelo navegador do celular
    Quando registra a execução de uma preventiva
    Então o formulário cabe em uma única tela, sem rolagem horizontal
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-registro-de-execucao.png`  
> **Telas a representar:** Formulário de registro de execução (descrição, custo e tempo gasto); Lista de peças utilizadas; Registro de execução de preventiva (versão celular).

![Wireframe - Registro de Execução de Serviço](./img/wireframe-registro-de-execucao.png)

---

### FN-10: Autenticação e Controle de Acesso por Perfil

> **Valor de Negócio:** Protege as informações de manutenção, garantindo que cada perfil (gestor, técnico e operador) veja e altere apenas o que lhe cabe. Atende ao requisito não funcional de segurança RNF.4.

> **Origem:** funcionalidade F10 do backlog da Etapa 1.

#### HU-028: Entrar no sistema com e-mail e senha

**Descrição (Padrão Connextra):**

```
Como um usuário cadastrado,
eu quero entrar no sistema com meu e-mail e minha senha,
para acessar as funcionalidades disponíveis para o meu perfil.
```

**Dependências:**

- [x] Nenhuma (história independente)  
- [ ] Depende de: [HU-XXX]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Entrar no sistema com e-mail e senha

  Cenário 1: Usuário entra com credenciais válidas
    Dado que o usuário "marcos@empresa.com" está cadastrado com a senha "Senha@123"
    E está na tela de login
    Quando preenche o e-mail e a senha corretos
    E clica no botão "Entrar"
    Então o sistema autentica o usuário
    E redireciona para a página inicial do seu perfil

  Cenário 2: Usuário informa credenciais inválidas [Exceção]
    Dado que o usuário está na tela de login
    Quando informa um e-mail cadastrado e uma senha incorreta
    E clica no botão "Entrar"
    Então o sistema exibe a mensagem de erro: "E-mail ou senha inválidos"
    E não indica qual dos dois campos está incorreto
    E mantém o usuário na tela de login

  Cenário 3: Usuário deixa campos em branco [Validação]
    Dado que o usuário está na tela de login
    Quando clica no botão "Entrar" sem preencher e-mail e senha
    Então o sistema exibe a mensagem de erro: "Informe e-mail e senha"
    E não realiza a autenticação
```

---

#### HU-029: Cadastrar usuário e definir perfil

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero cadastrar usuários informando nome, e-mail, senha inicial e perfil (gestor, técnico ou operador),
para que cada pessoa da empresa tenha o acesso adequado à sua função.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-028]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cadastrar usuário e definir perfil

  Cenário 1: Gestor cadastra um técnico
    Dado que o gestor está autenticado e na tela "Novo usuário"
    Quando preenche os campos:
      | Campo | Valor |
      | Nome | Marcos Silva |
      | E-mail | marcos@empresa.com |
      | Senha | Senha@123 |
      | Perfil | Técnico |
    E clica no botão "Salvar"
    Então o sistema cria o usuário com o perfil "Técnico"
    E exibe a mensagem de sucesso: "Usuário cadastrado com sucesso!"

  Cenário 2: Gestor informa e-mail já cadastrado [Exceção]
    Dado que o e-mail "marcos@empresa.com" já está cadastrado
    Quando o gestor tenta cadastrar outro usuário com esse e-mail
    Então o sistema exibe a mensagem de erro: "E-mail já cadastrado"
    E não cria o usuário

  Cenário 3: Gestor informa senha fraca [Validação]
    Dado que o gestor está na tela "Novo usuário"
    Quando informa a senha "123"
    E clica no botão "Salvar"
    Então o sistema exibe a mensagem de erro: "Senha deve ter no mínimo 8 caracteres"
    E não cria o usuário

  Cenário 4: Senha é armazenada de forma protegida [Segurança]
    Dado que o gestor cadastrou um usuário com a senha "Senha@123"
    Quando o registro do usuário é consultado no banco de dados
    Então a senha está armazenada com hash
    E não aparece em texto puro
```

---

#### HU-030: Restringir o acesso às funcionalidades por perfil

**Descrição (Padrão Connextra):**

```
Como Carlos, gestor de manutenção,
eu quero que cada perfil acesse apenas as funcionalidades permitidas para ele,
para que as informações de manutenção não sejam vistas nem alteradas por quem não deve.
```

**Dependências:**

- [ ] Nenhuma (história independente)  
- [x] Depende de: [HU-028], [HU-029]

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Restringir o acesso às funcionalidades por perfil

  Cenário 1: Usuário sem autenticação é enviado ao login [Exceção]
    Dado que o usuário não está autenticado
    Quando tenta acessar diretamente a lista de equipamentos
    Então o sistema redireciona o usuário para a tela de login

  Cenário 2: Operador tenta acessar área restrita [Exceção]
    Dado que a operadora Ana está autenticada com o perfil "Operador"
    Quando tenta acessar o relatório de custos
    Então o sistema exibe a mensagem: "Acesso negado"
    E não exibe nenhum dado do relatório

  Cenário 3: Técnico não acessa o cadastro de usuários [Exceção]
    Dado que o técnico Marcos está autenticado com o perfil "Técnico"
    Quando tenta acessar a tela "Novo usuário"
    Então o sistema exibe a mensagem: "Acesso negado"

  Cenário 4: Gestor acessa todas as funcionalidades
    Dado que o gestor Carlos está autenticado com o perfil "Gestor"
    Quando navega pelas funcionalidades do sistema
    Então o sistema permite o acesso a todas elas
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-autenticacao-e-acesso.png`  
> **Telas a representar:** Tela de login; Cadastro de usuários com seleção de perfil; Tela de acesso negado.

![Wireframe - Autenticação e Controle de Acesso por Perfil](./img/wireframe-autenticacao-e-acesso.png)

---

## 3. VALIDAÇÃO INVEST

> A tabela resume a checagem de cada história. A coluna **I** marca "Não" quando a história depende de outra, o que não a impede de caber no MVP, apenas define a ordem de desenvolvimento (ver ondas no backlog da Etapa 1).

| História | I | N | V | E | S | T | Observação |
| :---- | :----: | :----: | :----: | :----: | :----: | :----: | :---- |
| **HU-001** | Sim | Sim | Sim | Sim | Sim | Sim | Independente |
| **HU-002** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-001 |
| **HU-003** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-001 |
| **HU-004** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-001 |
| **HU-005** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-004 |
| **HU-006** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-004 |
| **HU-007** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-001 |
| **HU-008** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-007 |
| **HU-009** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-007 |
| **HU-010** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-025 |
| **HU-011** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-010 |
| **HU-012** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-010 |
| **HU-013** | Sim | Sim | Sim | Sim | Sim | Sim | Independente |
| **HU-014** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-007, HU-013 |
| **HU-015** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-014, HU-025 |
| **HU-016** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-025 |
| **HU-017** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-025 |
| **HU-018** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-016 |
| **HU-019** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-025 |
| **HU-020** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-019 |
| **HU-021** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-019 |
| **HU-022** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-004 |
| **HU-023** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-022 |
| **HU-024** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-022 |
| **HU-025** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-004 |
| **HU-026** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-025 |
| **HU-027** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-007, HU-025 |
| **HU-028** | Sim | Sim | Sim | Sim | Sim | Sim | Independente |
| **HU-029** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-028 |
| **HU-030** | Não | Sim | Sim | Sim | Sim | Sim | Depende de HU-028, HU-029 |

**Leitura da tabela.** **N**egociável: nenhuma história fixa solução técnica, apenas o comportamento esperado, e os pontos em aberto da seção 4 ficam para conversa com o cliente. **V**aliosa: cada história entrega algo observável a uma das três personas. **E**stimável: todas têm 2 a 5 pontos, com escopo bem delimitado pelos cenários. **S**mall: a maior estimativa é de 5 pontos, o que cabe em um sprint de 2 a 3 dias de desenvolvimento por pessoa. **T**estável: cada história tem de 3 a 4 cenários com resultado observável.

---

## 4. PREMISSAS E PONTOS EM ABERTO

Pontos assumidos durante o refinamento e que devem ser validados com o cliente (professor/Product Owner):

- **Código do equipamento (HU-001):** foi incluído um código único (por exemplo, número de patrimônio) para identificar cada equipamento, além dos campos previstos no backlog da Etapa 1.
- **Horizonte da periodicidade (HU-007):** ao agendar uma preventiva, o sistema gera as ocorrências dos próximos 12 meses. O backlog da Etapa 1 já indicava que as regras de repetição precisam de validação.
- **Status do chamado (HU-006, HU-023):** além de aberto, em andamento e concluído, foi considerado o status "Cancelado" para solicitações abertas por engano.
- **Conceito de falha (FN-07):** assumido como toda manutenção corretiva concluída. O limite padrão de falhas recorrentes é configurável (HU-020).
- **Canal dos alertas (FN-05):** nesta etapa, os alertas aparecem na central de alertas do sistema. O envio por e-mail permanece em aberto, conforme o backlog da Etapa 1.
- **Alertas de atraso (HU-015):** dependem do registro de execução (HU-025), pois só é possível saber se uma preventiva foi realizada depois que o técnico registra o serviço.
- **Exportação de relatório (HU-018):** é uma sugestão de refinamento, não prevista no backlog da Etapa 1, com prioridade baixa e sujeita a corte se faltar tempo.
- **Requisitos não funcionais:** os cenários de desempenho, usabilidade e segurança de HU-004, HU-010, HU-014, HU-029 e HU-030 refletem os RNF.1, RNF.4, RNF.5 e RNF.6 da Etapa 1.
