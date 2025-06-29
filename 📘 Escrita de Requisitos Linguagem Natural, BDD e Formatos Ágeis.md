#### Como documentar requisitos de forma eficiente utilizando linguagem natural estruturada, critérios de aceitação no formato BDD e os modelos de escrita mais usados em ambientes ágeis como Scrum e Kanban.

---

## 📝 1. Linguagem Natural Estruturada

A linguagem natural estruturada é um dos formatos mais utilizados para especificação de requisitos. Diferente de uma redação livre, ela segue um padrão para reduzir ambiguidades.

### 🔹 Padrão típico:

> “O sistema deve [ação] quando [condição] de modo que [objetivo/resultados].”

### ✅ Exemplo:

> “O sistema deve permitir que o usuário recupere a senha quando esquecer seu login, de modo que possa redefini-la por e-mail.”

---

## 🤖 2. BDD – Behavior Driven Development

BDD é uma técnica de especificação baseada em comportamento que permite descrever requisitos como histórias de usuário com exemplos de uso.

### 🔹 Formato Gherkin:

> **Cenário: Recuperação de senha com e-mail válido**

> **Dado** que o usuário está na tela de login

> **E** clicou em "Esqueci minha senha"

> **Quando** informar um e-mail válido

> **Então** o sistema envia um link de recuperação por e-mail

### 🎯 Benefícios:
- Facilita testes automatizados
- Integra times técnicos e de negócio
- Foco no comportamento esperado

---

## 🚀 3. Modelos Ágeis para Especificação de Requisitos

Em contextos ágeis, os requisitos são comumente documentados como **histórias de usuário**, **critérios de aceitação** e **tarefas técnicas**.

### 📌 História de Usuário (User Story):

> “Como [tipo de usuário], eu quero [ação] para [benefício].”

**Exemplo:**
> “Como cliente, eu quero acompanhar meu pedido em tempo real para saber quando ele chegará.”

---

### ✅ Critérios de Aceitação:

Lista de condições que definem quando a história é considerada completa.

**Exemplo:**
- O cliente pode visualizar o status “em rota” no pedido.
- O tempo estimado de entrega é atualizado automaticamente.
- O pedido aparece com ícone de status na lista.

---

### 🧩 Tarefas Técnicas:

Itens detalhados para implementação:

- Criar endpoint de rastreamento
- Integrar API de logística
- Atualizar interface do painel de pedidos

---

## 🧠 Dicas de Boas Práticas

- Evite termos ambíguos (ex: rápido, intuitivo, seguro)
- Prefira frases curtas e diretas
- Valide os requisitos com stakeholders antes do desenvolvimento
- Use ferramentas como Jira, Trello ou Notion para registrar requisitos em ambientes ágeis

---

## 🔗 Recursos Úteis

- [Scrum Guide (2020)](https://scrumguides.org)
- [Cucumber Gherkin Reference](https://cucumber.io/docs/gherkin/)

---

### 🖋️ Créditos

> Conteúdo criado por **@produtoriadigital**
----------
# 📗 Escrita de Requisitos: Linguagem Natural, BDD e Formatos Ágeis

Explore os principais formatos utilizados para expressar requisitos de forma clara, objetiva e alinhada com metodologias ágeis.

- Linguagem natural estruturada
- BDD com Gherkin
- Critérios de aceite
...

👉 Voltar para [Home](Home)
