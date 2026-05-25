# Casos de Teste — Step-by-Step

---

## CT-01 — Login com credenciais válidas

| Campo | Informação |
|---|---|
| **ID** | CT-01 |
| **User Story** | US-01 — Login de usuário |
| **Épico** | EP-01 — Autenticação e acesso |
| **Tipo** | Funcional — Caixa-Preta |
| **Nível** | Sistema |
| **Prioridade** | Alta |

### Pré-condições
- Usuário cadastrado na plataforma com e-mail `usuario.teste@swaglabs.com` e senha `Senha@123`
- Navegador atualizado
- Acesso à URL: `https://www.saucedemo.com`

### Dados de entrada
| Campo | Valor |
|---|---|
| E-mail | `usuario.teste@swaglabs.com` |
| Senha | `Senha@123` |

### Passos

| # | Ação | Dados |
|---|---|---|
| 1 | Acessar a URL da aplicação | `https://www.saucedemo.com` |
| 2 | Verificar que a página de login é exibida | — |
| 3 | Inserir o e-mail no campo "Username" | `usuario.teste@swaglabs.com` |
| 4 | Inserir a senha no campo "Password" | `Senha@123` |
| 5 | Clicar no botão "Login" | — |
| 6 | Verificar o redirecionamento para a página de produtos | — |

### Resultado esperado
- O sistema autentica o usuário com sucesso
- O usuário é redirecionado para `/inventory.html`
- A página de produtos é exibida corretamente
- O nome do usuário é exibido no menu lateral

### Resultado obtido
> _Preencher durante a execução_

### Status
- [ ] Passou
- [ ] Falhou
- [ ] Bloqueado

### Pós-condições
- Usuário está autenticado na plataforma

---

## CT-02 — Login com senha incorreta

| Campo | Informação |
|---|---|
| **ID** | CT-02 |
| **User Story** | US-01 — Login de usuário |
| **Épico** | EP-01 — Autenticação e acesso |
| **Tipo** | Funcional — Caixa-Preta |
| **Nível** | Sistema |
| **Prioridade** | Alta |

### Pré-condições
- Usuário cadastrado na plataforma com e-mail `usuario.teste@swaglabs.com`
- Navegador atualizado
- Acesso à URL: `https://www.saucedemo.com`

### Dados de entrada
| Campo | Valor |
|---|---|
| E-mail | `usuario.teste@swaglabs.com` |
| Senha | `senhaerrada123` |

### Passos

| # | Ação | Dados |
|---|---|---|
| 1 | Acessar a URL da aplicação | `https://www.saucedemo.com` |
| 2 | Verificar que a página de login é exibida | — |
| 3 | Inserir o e-mail no campo "Username" | `usuario.teste@swaglabs.com` |
| 4 | Inserir uma senha incorreta no campo "Password" | `senhaerrada123` |
| 5 | Clicar no botão "Login" | — |
| 6 | Verificar que uma mensagem de erro é exibida | — |
| 7 | Verificar que o usuário permanece na página de login | — |

### Resultado esperado
- O sistema não autentica o usuário
- Uma mensagem de erro genérica é exibida (ex: "Username and password do not match")
- O usuário permanece na tela de login
- Nenhum dado sensível é exposto na mensagem

### Resultado obtido
> _Preencher durante a execução_

### Status
- [ ] Passou
- [ ] Falhou
- [ ] Bloqueado

### Pós-condições
- Usuário não está autenticado
- Nenhuma sessão foi criada
