# AWS Step Functions - Workflows Automatizados

![DIO](https://img.shields.io/badge/DIO-Bootcamp-blueviolet)
![AWS](https://img.shields.io/badge/AWS-Step_Functions-FF9900?logo=amazon-aws)

> **Laboratorio de documentacao** - Consolidando conceitos e praticas de automacao de workflows com AWS Step Functions.

---

## Indice

- [O que e AWS Step Functions?](#o-que-e-aws-step-functions)
- [Conceitos Fundamentais](#conceitos-fundamentais)
- [Tipos de Workflow](#tipos-de-workflow)
- [Amazon States Language (ASL)](#amazon-states-language-asl)
- [Estados (States)](#estados-states)
- [Padroes de Integracao](#padroes-de-integracao)
- [Tratamento de Erros](#tratamento-de-erros)
- [Casos de Uso](#casos-de-uso)
- [Exemplos Praticos](#exemplos-praticos)
- [Referencias](#referencias)

---

## O que e AWS Step Functions?

AWS Step Functions e um servico de orquestracao serverless que permite coordenar multiplos servicos AWS em workflows visuais e resilientes. Ele gerencia estado, logica de negocio, retry, paralelismo e tratamento de falhas - eliminando a necessidade de escrever codigo de coordenacao manual.

### Por que usar?

| Problema | Solucao |
|----------|---------|
| Logica de orquestracao espalhada | Workflow centralizado e visivel |
| Tratamento manual de erros | Politicas de Retry/Catch nativas |
| Debug dificil de pipelines | Console com visualizacao grafica |
| Acoplamento entre servicos | Estados desacoplados e reutilizaveis |

---

## Conceitos Fundamentais

| Conceito | Descricao |
|----------|-----------|
| State Machine (Maquina de Estado) | Definicao do workflow em ASL (JSON) |
| State (Estado) | Cada etapa individual do workflow |
| Task | Estado que executa trabalho (Lambda, API, etc.) |
| Execution | Execucao em tempo real da state machine |
| Activity | Worker externo gerenciado pelo Step Functions |
| Transition | Movimento entre estados |
| Input/Output | Dados JSON que fluem entre estados |

---

## Tipos de Workflow

### Standard Workflow

- Duracao maxima: 1 ano
- Garantia: Exactly-once
- 2.000 execucoes/s, 4.000 transicoes/s
- Preco por transicao de estado
- Historico no console Step Functions

**Ideal para:** workflows longos, auditaveis e com rastreabilidade completa.

### Express Workflow

- Duracao maxima: 5 minutos
- Garantia: At-least-once
- 100.000 execucoes/s, transicoes quase ilimitadas
- Preco por numero e duracao
- Historico no CloudWatch Logs

**Ideal para:** workloads de alto throughput, streaming de dados, ingestao IoT.

---

## Amazon States Language (ASL)

O ASL e uma linguagem JSON que define todo o workflow de uma state machine.



### Campos Principais

- **StartAt** - Estado inicial
- **States** - Todos os estados do workflow
- **Type** - Tipo do estado (Task, Pass, Choice, Wait, Succeed, Fail, Parallel, Map)
- **Next** - Proximo estado
- **End** - Marca como terminal
- **Resource** - ARN do recurso

---

## Estados (States)

| Tipo | Funcao |
|------|--------|
| **Task** | Executa trabalho (Lambda, API, Batch, Glue) |
| **Pass** | Transformacao simples sem servico externo |
| **Choice** | Logica condicional (if/else) |
| **Wait** | Espera por tempo ou timestamp |
| **Succeed** | Encerra com sucesso |
| **Fail** | Encerra com erro |
| **Parallel** | Executa ramos em paralelo |
| **Map** | Itera sobre um array de itens |

---

## Padroes de Integracao

1. **Request Response** (padrao) - Chama servico, espera resposta HTTP
2. **Run a Job (.sync)** - Chama job longo, espera completar (Batch, Glue, ECS)
3. **Wait for Callback (.waitForTaskToken)** - Espera callback externo (aprovacao humana)

---

## Tratamento de Erros

**Retry** - Tentativas automaticas com backoff exponencial.



Erros predefinidos: States.Timeout, States.TaskFailed, States.ALL.

**Catch** - Estado alternativo quando ocorre erro.



---

## Casos de Uso

| Caso | Descricao |
|------|-----------|
| Orquestracao de microsservicos | Lambda + API Gateway + DynamoDB |
| ETL com Glue | Glue Job -> Athena -> S3 -> notificacao |
| Processamento de pedidos | Validar -> pagar -> separar -> enviar |
| Aprovacao humana | Workflow com callback de aprovacao |
| Transcodificacao de video | MediaConvert paralelo |
| Ingestao IoT | Milhoes de eventos/s com Express |
| Chatbots com Bedrock | GenAI + validacao |

---

## Exemplos Praticos

Pasta  com 5 exemplos ASL (JSON):

1. **fluxo-aprovacao-pedido.json** - Choice + WaitForTaskToken (aprovacao humana)
2. **processamento-paralelo.json** - Parallel com 3 Lambdas
3. **batch-map.json** - Map processando array de itens
4. **error-handling.json** - Retry/Catch com multiplos niveis
5. **pipeline-etl.json** - Glue + Athena + notificacao completa

---

## Referencias

- [Documentacao Oficial AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
- [Amazon States Language (ASL)](https://docs.aws.amazon.com/step-functions/latest/dg/amazon-states-language-step-functions.html)
- [AWS Step Functions Workshop](https://catalog.workshops.aws/stepfunctions)

---

## Autora

**Ever Maria T. Ferreira**

[LinkedIn](https://linkedin.com/in/evermaria) | [GitHub](https://github.com/everferreira) | [YouTube](https://youtube.com/@everCodes)

---

<p align="center">
  | Com ❤ por Ever Ferreira - Desafio DIO (cenario ficticio) - Dados ficticios |
</p>
