# Fluxo de Trabalho — SwagLabs Shopping

## 📌 Metodologia
Scrum — sprints de 2 semanas, com cerimônias de Planning, Daily, Review e Retrospectiva.

---

## 🔄 Fluxo de Trabalho das Tarefas (JIRA)

```
[ Backlog ] → [ To Do ] → [ In Progress ] → [ In Review ] → [ Done ]
```

| Status | Descrição |
|---|---|
| **Backlog** | Item mapeado mas ainda não priorizado para a sprint |
| **To Do** | Item selecionado na planning para a sprint atual |
| **In Progress** | Desenvolvimento ou teste em andamento |
| **In Review** | Aguardando revisão de código ou validação de QA |
| **Done** | Item concluído, testado e aceito |

---

## 🐛 Ciclo de Vida do Bug

```
[ Novo ] → [ Em Análise ] → [ Em Correção ] → [ Aguardando Reteste ]
              ↓                                        ↓
          [ Rejeitado ]                    [ Fechado ] ou [ Reaberto ]
```

| Status | Descrição |
|---|---|
| **Novo** | Bug identificado e registrado pelo QA |
| **Em Análise** | Dev avaliando se é realmente um bug ou comportamento esperado |
| **Rejeitado** | Comportamento esperado ou duplicado — bug encerrado sem correção |
| **Em Correção** | Dev trabalhando na correção |
| **Aguardando Reteste** | Correção entregue, aguardando validação do QA |
| **Fechado** | Bug corrigido e validado pelo QA |
| **Reaberto** | Correção insuficiente — bug retorna para o dev |

---

## 📋 Informações obrigatórias no registro de um bug

- **Título:** descrição curta e objetiva
- **Ambiente:** produção / homologação / desenvolvimento
- **Passos para reproduzir:** numerados e detalhados
- **Resultado obtido:** o que aconteceu
- **Resultado esperado:** o que deveria acontecer
- **Evidências:** prints, vídeos, logs
- **Severidade:** Crítico / Alto / Médio / Baixo
- **Prioridade:** Urgente / Alta / Média / Baixa

---

## 🗂️ Épicos do Projeto

| Épico | Descrição |
|---|---|
| EP-01 | Autenticação e acesso do usuário |
| EP-02 | Catálogo e listagem de produtos |
| EP-03 | Carrinho de compras |
| EP-04 | Checkout e pagamento |
| EP-05 | Perfil e dados do usuário |
