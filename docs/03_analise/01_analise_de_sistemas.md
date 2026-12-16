# ETAPA 3: ANÁLISE DE SISTEMAS

ManuTec: Sistema de Controle e Gerenciamento de Manutenção de Equipamentos

---

## 0. Base desta etapa

Esta etapa usa como base os documentos das etapas anteriores:

| Documento | Onde está | Para que usamos |
| :---- | :---- | :---- |
| Backlog Refinado (Etapa 2) | [`../02_refinamento/01_product_backlog_refinado.md`](../02_refinamento/01_product_backlog_refinado.md) | Encontrar as classes, as regras de negócio e os cenários Gherkin |
| Personas (Etapa 1) | [`../01_descoberta/02_personas.md`](../01_descoberta/02_personas.md) | Definir os atores dos diagramas: Carlos, Marcos e Ana |
| Requisitos não funcionais (Etapa 1) | [`../01_descoberta/03_product_backlog.md`](../01_descoberta/03_product_backlog.md) | Conferir se os fluxos respeitam os RNFs |

As histórias de prioridade crítica do MVP são: HU-001 (cadastrar equipamento), HU-004 (abrir solicitação), HU-007 (agendar manutenção preventiva), HU-025 (registrar execução de serviço corretivo), HU-028 (entrar no sistema) e HU-029 (cadastrar usuário).

Os diagramas de sequência mostram a HU-004 e a HU-025. Juntas, elas formam o ciclo principal do produto: o problema é comunicado e depois o serviço é executado e registrado no histórico do equipamento.

Observação sobre os nomes: no backlog, "solicitação" (HU-004 a HU-006) e "chamado" (HU-022 a HU-025) são o mesmo objeto. A solicitação nº 123 é o chamado nº 123. No modelo, os dois são representados pela classe `Chamado`.

---

## 1. CARTÕES CRC

#### Cartão CRC: `Usuario`

| Responsabilidades | Colaboradores |
| :---- | :---- |
| Sabe: nome, e-mail, senha (guardada com hash), perfil (gestor, técnico ou operador), se a conta está ativa e quantos dias de antecedência quer nos alertas (de 1 a 30) | `Chamado` |
| Faz: valida o formato do e-mail e a senha (mínimo de 8 caracteres) | `RegistroExecucao` |
| Faz: autentica e-mail e senha, sem informar qual dos dois está errado | `Alerta` |
| Faz: informa se o perfil tem permissão para uma funcionalidade | |

#### Cartão CRC: `Equipamento`

| Responsabilidades | Colaboradores |
| :---- | :---- |
| Sabe: código (único), nome, tipo, localização, data de aquisição e situação (ativo, em manutenção ou desativado) | `Chamado` |
| Faz: valida o cadastro (campos obrigatórios, código único e data de aquisição que não seja futura) | `AgendamentoPreventivo` |
| Faz: lista os equipamentos ativos, edita os dados e altera a situação | `RegistroExecucao` |
| Faz: guarda e consulta o histórico de manutenções do equipamento | |

#### Cartão CRC: `Chamado`

| Responsabilidades | Colaboradores |
| :---- | :---- |
| Sabe: número, descrição, urgência, status (aberto, em andamento, concluído ou cancelado), data de abertura, prazo, data de início, quem abriu e o técnico responsável | `Usuario` |
| Faz: abre a solicitação, valida equipamento e descrição e gera o número | `Equipamento` |
| Faz: cancela a solicitação (só se estiver aberta e sem técnico) | `RegistroExecucao` |
| Faz: atribui a um técnico com prazo (que não pode ser anterior a hoje) e não aceita chamado já concluído | |
| Faz: inicia o atendimento (só o técnico responsável) e conclui o serviço criando o registro de execução | |

#### Cartão CRC: `AgendamentoPreventivo`

| Responsabilidades | Colaboradores |
| :---- | :---- |
| Sabe: equipamento, data da primeira revisão, periodicidade e se está ativo | `Equipamento` |
| Faz: valida o agendamento (campos obrigatórios e data que não seja anterior a hoje) | `OcorrenciaPreventiva` |
| Faz: gera as ocorrências dos próximos 12 meses a partir da primeira revisão | |
| Faz: cancela a periodicidade | |

#### Cartão CRC: `OcorrenciaPreventiva`

| Responsabilidades | Colaboradores |
| :---- | :---- |
| Sabe: data prevista e status (pendente, realizada ou atrasada) | `AgendamentoPreventivo` |
| Faz: reagenda a própria data | `RegistroExecucao` |
| Faz: registra a realização e impede que a mesma ocorrência seja registrada duas vezes | `Alerta` |
| Faz: informa se está próxima do vencimento ou atrasada | |

#### Cartão CRC: `RegistroExecucao`

| Responsabilidades | Colaboradores |
| :---- | :---- |
| Sabe: descrição do serviço, custo, tempo gasto, data do registro, técnico que executou e peças usadas | `Chamado` |
| Faz: valida os dados (descrição obrigatória e custo maior ou igual a zero) | `OcorrenciaPreventiva` |
| Faz: adiciona e remove peças | `PecaUtilizada` |
| Faz: serve de base para o histórico do equipamento e para os relatórios de custos e de falhas | `Equipamento` |
| | `Usuario` |

#### Cartão CRC: `PecaUtilizada`

| Responsabilidades | Colaboradores |
| :---- | :---- |
| Sabe: nome da peça e quantidade usada | `RegistroExecucao` |
| Faz: valida que a quantidade é maior que zero | |

#### Cartão CRC: `Alerta`

| Responsabilidades | Colaboradores |
| :---- | :---- |
| Sabe: tipo (próximo do vencimento ou atrasado), mensagem, data de geração, se já foi lido e quem é o destinatário | `OcorrenciaPreventiva` |
| Faz: é gerado para o gestor em até 5 minutos depois de detectada a situação (RNF.6) | `Usuario` |
| Faz: marca o alerta como lido | |

Algumas funcionalidades do backlog não viraram classes:

- Os relatórios de custos e de falhas (HU-016 a HU-021) e o painel de chamados (HU-024) são consultas feitas sobre os dados de `RegistroExecucao` e `Chamado`. Eles não têm dados próprios.
- O controle de acesso por perfil (HU-030) fica com `Usuario`, na operação `possuiPermissao`.

Validação rápida do CRC:

- [x] Cada classe possui um papel único e bem definido (não está sobrecarregada)?
- [x] Todo colaborador listado realmente existe como um Cartão CRC (ou é um sistema externo)?
- [x] Todas as entidades citadas nas HU do MVP foram contempladas?

---

## 2. MODELO DE DOMÍNIO (DIAGRAMA DE CLASSES DE ANÁLISE)

Localização da imagem: `docs/03_analise/img/modelo-dominio.png`

![Modelo de Domínio - MVP](./img/modelo-dominio.png)

Valores possíveis dos atributos que usam listas fixas:

| Atributo | Valores |
| :---- | :---- |
| `Perfil` | Gestor, Técnico, Operador |
| `SituacaoEquipamento` | Ativo, Em manutenção, Desativado |
| `Urgencia` | Baixa, Média, Alta |
| `StatusChamado` | Aberto, Em andamento, Concluído, Cancelado |
| `Periodicidade` | Semanal, Mensal, Trimestral, Semestral, Anual |
| `StatusOcorrencia` | Pendente, Realizada, Atrasada |
| `TipoAlerta` | Próximo do vencimento, Atrasado |

Validação rápida:

- [x] Todas as classes e colaborações dos Cartões CRC aparecem no diagrama com os mesmos nomes?
- [x] Não há classes desconectadas (órfãs)?
- [x] Todas as associações possuem multiplicidade definida nas duas pontas?

---

## 3. DIAGRAMAS DE SEQUÊNCIA (FLUXOS CRÍTICOS DO MVP)

### 3.1 HU-004: Abrir solicitação de manutenção

A operadora Ana abre uma solicitação para comunicar um problema em um equipamento. Este fluxo testa as colaborações da interface com `Equipamento` e `Chamado`.

Localização da imagem: `docs/03_analise/img/seq-hu004.png`

![Diagrama de Sequência - HU-004](./img/seq-hu004.png)

Cenários do Gherkin da Etapa 2 usados:

- Caminho feliz: Cenário 1, "Operadora abre solicitação com dados válidos". O chamado é criado com status "Aberto" e o sistema mostra a mensagem "Solicitação #123 aberta com sucesso!".
- Bloco `alt`: Cenário 3, "Operadora deixa a descrição em branco". O sistema mostra "Descreva o problema encontrado" e não cria a solicitação.

Validação rápida:

- [x] Os nomes das classes e mensagens batem com os Cartões CRC e o Modelo de Domínio?
- [x] O bloco `alt` (alternativo) reflete um cenário de exceção documentado no Gherkin da Etapa 2?
- [x] As interações respeitam os RNFs definidos na Etapa 1? O RNF.5 pede que a solicitação seja aberta em até 5 cliques, e o fluxo usa uma tela e um envio. O RNF.4 também é atendido, pois o perfil Operador já foi verificado no login.

---

### 3.2 HU-025: Registrar execução de serviço corretivo

O técnico Marcos conclui um chamado que estava em andamento, e o serviço passa a fazer parte do histórico do equipamento. Este fluxo testa as colaborações de `Chamado` com `RegistroExecucao` e `Equipamento`.

Localização da imagem: `docs/03_analise/img/seq-hu025.png`

![Diagrama de Sequência - HU-025](./img/seq-hu025.png)

Cenários do Gherkin da Etapa 2 usados:

- Caminho feliz: Cenário 1, "Técnico registra a execução de um chamado". O registro é salvo, o chamado passa para "Concluído" e o registro entra no histórico do equipamento.
- Bloco `alt` de exceção: Cenário 4, "Técnico tenta registrar execução em chamado já concluído". O sistema mostra "Este chamado já foi concluído" e não cria um novo registro.
- Bloco `alt` de validação, dentro do anterior: Cenários 2 e 3, custo negativo ou descrição em branco. O chamado não é concluído.

Validação rápida:

- [x] Os nomes das classes e mensagens batem com os Cartões CRC e o Modelo de Domínio?
- [x] O bloco `alt` (alternativo) reflete um cenário de exceção documentado no Gherkin da Etapa 2?
- [x] As interações respeitam os RNFs definidos na Etapa 1? O RNF.1 pede consulta rápida ao histórico, e o registro fica ligado ao `Equipamento`, o que facilita essa consulta. O RNF.4 é atendido porque o perfil Técnico já foi verificado no login. Também seguimos a regra da `constitution.md` de não gravar dados pessoais, como o e-mail do técnico, em logs.
