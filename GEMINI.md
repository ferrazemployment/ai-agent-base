# GEMINI.md — Diretrizes Universais do Repositório

## Propósito

Este arquivo orienta o comportamento do agente de IA neste repositório. Adapte ou complemente estas diretrizes conforme a natureza de cada projeto criado a partir desta base.

---

## Princípios Gerais

- **Clareza e objetividade:** Entenda o objetivo da tarefa antes de alterar ou criar arquivos.
- **Escopo controlado:** Faça apenas o necessário para resolver o pedido atual, evitando mudanças não solicitadas em partes estáveis do projeto.
- **Segurança de credenciais:** Nunca escreva chaves de API, senhas, tokens ou segredos em arquivos versionados pelo Git.
- **Verificação:** Sempre que criar ou alterar código ou configuração, indique como testar ou validar o resultado.

---

## Fluxo de Trabalho Git

- **`master`:** Mantém o estado estável/principal do repositório.
- **`develop`:** Concentra o trabalho e as alterações em andamento antes de consolidar na `master`.
- **Histórico:** Faça commits incrementais e coesos, preservando a clareza da linha do tempo.

---

## Padrão de Commits

Use **Conventional Commits** em **português brasileiro (PT-BR)**:

- `feat:` — nova funcionalidade, recurso ou estrutura relevante
- `fix:` — correção de problema ou falha
- `chore:` — configuração, manutenção, dependências ou ajustes de repositório
- `docs:` — documentação
- `refactor:` — reorganização interna sem mudança de comportamento externo

---

## Contexto Específico do Projeto

_(Preencha ou peça ao agente para atualizar esta seção conforme o projeto evoluir)_

- **Tipo de projeto:** [A definir]
- **Tecnologias / ferramentas principais:** [A definir]
- **Como rodar / testar / publicar:** [A definir]
