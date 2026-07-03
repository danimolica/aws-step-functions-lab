# aws-step-functions-lab
Laboratório de estudos sobre AWS Step Functions, com anotações, conceitos, exemplos de workflows e aprendizados obtidos durante a prática.

## 📌 Objetivo

Este repositório reúne anotações e aprendizados adquiridos durante o laboratório de **AWS Step Functions**.

O objetivo é consolidar os principais conceitos relacionados à criação e orquestração de workflows serverless utilizando o serviço AWS Step Functions, servindo como material de consulta para estudos futuros.

---

## 📖 O que são AWS Step Functions?

O AWS Step Functions é um serviço de orquestração da AWS que permite coordenar diferentes serviços e funções em um fluxo de trabalho (workflow).

Com ele é possível:

- Automatizar processos de negócio;
- Coordenar funções AWS Lambda;
- Integrar diversos serviços da AWS;
- Implementar fluxos com decisões, paralelismo e tratamento de erros;
- Criar aplicações serverless mais organizadas e resilientes.

---

## 🔄 Principais conceitos estudados

### State Machine

Uma State Machine representa o fluxo completo de execução da aplicação.

Cada etapa do processo é representada por um **State**, que pode executar uma ação específica.

---

### Tipos de States

Durante o laboratório foram estudados alguns tipos de estados, como:

- Task
- Choice
- Pass
- Wait
- Parallel
- Map
- Succeed
- Fail

Cada um possui uma finalidade específica dentro do workflow.

---

### Amazon States Language (ASL)

As máquinas de estado são definidas utilizando a **Amazon States Language (ASL)**, baseada em JSON.

Ela permite definir:

- Estados
- Transições
- Condições
- Entradas e saídas
- Tratamento de erros

---

## 🚀 Benefícios do AWS Step Functions

- Orquestração visual de workflows
- Integração nativa com diversos serviços AWS
- Escalabilidade automática
- Alta disponibilidade
- Monitoramento através do CloudWatch
- Tratamento de erros e retentativas
- Redução da complexidade do código

---

## 📚 Aprendizados

Durante este laboratório foi possível compreender:

- Como criar uma State Machine;
- Como conectar diferentes etapas de um processo;
- Como utilizar decisões condicionais (Choice);
- Como tratar exceções e falhas;
- Como visualizar o fluxo de execução;
- Como facilitar a automação de aplicações serverless.

---

## 💡 Insights

- Step Functions reduz significativamente a complexidade de orquestrar diversos serviços.
- O fluxo visual facilita o entendimento da lógica da aplicação.
- O tratamento de erros é muito mais simples do que implementar manualmente.
- A integração com AWS Lambda torna possível criar aplicações totalmente serverless.

---

## 🛠 Tecnologias

- AWS Step Functions
- AWS Lambda
- Amazon CloudWatch
- Amazon States Language (ASL)

---

## 📌 Conclusão

Este laboratório proporcionou uma visão prática sobre a utilização do AWS Step Functions para construção de workflows serverless, reforçando conceitos importantes de automação, integração entre serviços e orquestração de processos na nuvem.
