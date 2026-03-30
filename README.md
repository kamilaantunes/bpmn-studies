### BPMN - Studies

# Modelagem de Processos - BPMN

> Revisão dos principais conceitos de processos de negócios e boas práticas de modelagem com a notcação BPMN (Business Process Model and Notation).


## Negócio
- Refere-se ao conjunto de **pessoas**, **processos** e **recursos** que  interagem para executar atividade que **entregam valor aos clientes** e **geram retorno às partes interessadas**.
- O termo *negócio* abrange todos os tipos de organizações - públicas ou privadas, com ou sem fins lucrativos, de qualquer porte e segmente.

## Processo de Negócio
- É o trabalho organizado que entrega valor diretamente aos clientes, ou que apoia e gerencia outros processos.
- Um processo de negócio pode ser ponta-a-ponta (end-to-end), interfunconal, transversal às área da empresa e pode cruzar fronteiras organizacionais para gerar valor.

## Estruturas Organizacionais e de Processo
1. **Vertical Functional** - foco em departamentos e hierarquias.
2. **Funcional com Processos em Segundo Plano** - processos existem, mas não são o foto principal.
3. **Processual com Funcional em Segundo Plano** - a visão por processos ganha destaque sobre a visão departamental.
4. **Processos Horizontais (Cross-Functional)** - estrutura orientada a processos ponta-a-ponta, com foco na entrega de valor.

## Hierarquia de Processos de Negócio

> Cadeia de Valor → Macroprocessos → Processos → Subprocessos → Atividade → Tarefas

## Tipos de Processos de Negócio
1. **Primários (Core Business)**
   - Processos interfuncionais ponta-a-ponta que **entregam valor direto ao cliente**.
   - _exemplo: venda de produto, atendimento ao cliente._
2. **Secundários (ou de Suporte)**
  - **Apoiam** os processos ou gerenciais.
  - _exemplo: gestão de RH, suporte técnico, contabilidade._
3. **Gerenciais**
    - **Planejam**, **monitoram** e **controlam** os demais processos.
    - Incluem atividades de **melhoria contínua**, **monitoramente de desempenho** e **análise de resultados**.
    - _exemplo: gestão de desempenho organizacional, governança de processos (BPM)._
   
## Modelagem de Processos (BPMN)
1. **Modelar e Desenhar**
   - Capturar, documentar e organizar **processos existentes**, mesmo que nunca tenham sido formalmente descritos.
2. **Modelar e Redesenhar**
   - Recriar, reinventar ou **otimizar processos existentes**, ou ainda **criar novos processos** alinhados à estratégia da organização.
  
## O que é BPMN?
- **_Business Process Model and Notation_** (BPMN) é um **padrão internacional de notação gráfica** criado pelo BPMI _(Business Process Management Initiative)_ e mantido pela OMG _(Object Mnagement Group)_.
- O objetivo é fornecer uma linguagem visual padronizada para modelar processos de forma compreensível tanto para analistas de negócios quanto para desenvolvedores.

# Elementos da BPMN

## **Atividades (Tarefas)**
- Chamadas de **atividades** ou **tarefas**, representam **ações executáveis** dentro do processo.
- Uma sequência de atividades compõe o **fluxo de trabalho**.
- _Símbolo: **retângulo com cantos arrendados**_.
- _exemplo: "regitar pedido", "validar pagamento", "enviar e-mail"_.

## **Atividade** ou **Subprocesso**?
- Se uma **atividade contém outras atividades dentro dela**, então ela é considerada um subprocesso.
- Caso **não contenha outras atividades**, é tratada como uma atividade simples.

## Tipos de Subprocesso
1. **Subprocesso Embutido (Embedded)**
   - Modelado **dentro do processo principal**, em nível detalhado.
   - Faz parte do mesmo contexto do processo e **não pode ser reutilizado**.
   - _exemplo: dentro do processo de vendas, o subprocesso "analisar crédito"._
2. **Subprocesso Reutilizável (Reusable / Call Activity)**
     - Pode ser chamado por diferentes processos.
     - Representa uma **atividade compartilhadada** entre vários fluxos.
     - _exemplo: subprocesso "emitir nota fiscal", reutilizado em processos de vendas e serviços._
3. **Suprocesso de Evento (Event Subprocess)**
   - É acionado por um evento específico dentro de um processo.
   - Pode **interromper** ou **não interromper** o fluxo principal.
  - _exemplo: subprocesso "cancelar pedido" acionado qunado ocorre o evento "solicitação de cancelamento recebida"_.

## Gateways
- Representam **decisões**, **bifurcações** ou **junções** no fluxo do processo.
- Permitem controlar o **fluxo condicional ou paralelo**.
- _Símbolo: losango_.

### Gateways Exclusivo (COR)
- Escolhe **apenas um caminho** entre várias opções.
- Pode ter **condições** ou seguir um **fluxo padrão**.
- _Símbolo: losango com "X"_
- _exemplo: se o pagamento for aprovado  → | enviar pedido | → se não | cancelar |_

### Gateway Paralelo (AND)
- **Todos os caminhos** são seguidos simultaneamente.
- Pode ser usado para **dividir ou sincronizar fluxos**.
- _Símbolo: losango com "+"_.
- _exemplo: processar pagamento **e** gerar nota fiscal em paralelo._

  ### Gateway Inclusivor (OR)
  - Um ou mais caminhos podem ser seguidos, **conforme condições avaliadas**.
  - _Símbolo: losango "O"_.
  - **Diferença principal**: o inclusivo **avalia múltiplas conições** e pode abrir mais de um fluxo simultaneamente.
 
### Gateway Baseado em Eventos
- Controlar o fluco **com base em eventos externos ou mensagens**.
- Espera que **um dos eventos definidos ocorra** para seguir o processo.
- _Símbolo: losango com **ícones de eventos internos**_.
- _exemplo: relógio, envelope_.

## Eventos
- São ocorrências que influenciam o fluxo do processo.
- Representados por **círculos**, variando a **espessura da borda** conforme o tipo.

⭘ | Início | Dispara o processo
⭙ | Intermediário | Acontece durante o processo
⭗ | Fim | Encerra o processo

- _exemplo de nomeação_: sempre o usar o _particípio passado_, como "pedido recebido" ou "pagamento confirmado".
> Existem eventos do tipo **catch** (esperam algo) e **throw** (lançam algo).

## Data Objects
- Representam dados produzidos, consumidos ou manipulados ao longo do processo.
- Mostram as entradas e saídas das atividades.
- _Símbolo: ícone de folha de papel_.
- _exemplo: documento de pedido, relatório, formulário._

## Pools e Lanes
- Definem **quem faz o quê** no processo.
- Usados para rerpesentar **participantes, departamentos ou sistemas**.

**_Pool_** representa uma organização ou participante principal.
**_Lane_** subdivisão da Pool, representando papéis, cargos ou áreas.

- _exemplo: pool "empresa" com lanes "financeiro", "comercial" e "cliente"_.

# Fluxos

## Fluxo de Sequência  (→)
- Defina a "ordenação de execução" das atividades dentro do processo.
- Conecta eventos, atividades e gateways.

## Fluxo de Sequência (o→)
- Representa **comunicação entre diferentes participantes** (pools).
- _exemplo: envio de mensagem de uma empresa para um cliente_.

## Associação (-->)
- Conecta **artefatos**, **anotações** ou **dados** às atividades.
- Mostra **entradas e saídas** de informações sem afetar o fluxo do processo.

<hr/>

### Referências
- OMG BPMN Specification - https://www.omg.org/spec/BPMN
- BPM CBOK - ABPMB International
- White, Stephen A. Introduction to BPMN
