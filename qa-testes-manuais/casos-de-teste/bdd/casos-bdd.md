# Casos de Teste — BDD (Gherkin)

---

## Funcionalidade: Login de usuário

**User Story:** US-01  
**Épico:** EP-01 — Autenticação e acesso do usuário  
**URL:** `https://www.saucedemo.com`

---

### Cenário 1: Login bem-sucedido com credenciais válidas

```gherkin
Funcionalidade: Login de usuário
  Como cliente
  Desejo realizar login na plataforma
  Para acessar minha conta e realizar compras

  Cenário: Login bem-sucedido com credenciais válidas
    Dado que o usuário está na página de login
    E o usuário possui cadastro com e-mail "usuario.teste@swaglabs.com" e senha "Senha@123"
    Quando o usuário preenche o campo "Username" com "usuario.teste@swaglabs.com"
    E o usuário preenche o campo "Password" com "Senha@123"
    E o usuário clica no botão "Login"
    Então o sistema deve autenticar o usuário com sucesso
    E o usuário deve ser redirecionado para a página de produtos
    E a URL deve conter "/inventory.html"
```

---

### Cenário 2: Login com senha incorreta

```gherkin
  Cenário: Login com senha incorreta
    Dado que o usuário está na página de login
    E o usuário possui cadastro com e-mail "usuario.teste@swaglabs.com"
    Quando o usuário preenche o campo "Username" com "usuario.teste@swaglabs.com"
    E o usuário preenche o campo "Password" com "senhaerrada123"
    E o usuário clica no botão "Login"
    Então o sistema não deve autenticar o usuário
    E uma mensagem de erro deve ser exibida
    E o usuário deve permanecer na página de login
```

---

## Funcionalidade: Adicionar produto ao carrinho

**User Story:** US-02  
**Épico:** EP-03 — Carrinho de compras

---

### Cenário 3: Adicionar produto disponível ao carrinho

```gherkin
Funcionalidade: Adicionar produto ao carrinho
  Como cliente autenticado
  Desejo adicionar produtos ao carrinho
  Para finalizar minha compra posteriormente

  Cenário: Adicionar produto disponível ao carrinho com sucesso
    Dado que o usuário está autenticado na plataforma
    E o usuário está na página de listagem de produtos
    E o produto "Sauce Labs Backpack" está disponível em estoque
    Quando o usuário clica no botão "Add to cart" do produto "Sauce Labs Backpack"
    Então o produto deve ser adicionado ao carrinho
    E o badge do ícone do carrinho deve exibir o número "1"
    E o botão do produto deve mudar para "Remove"
```

---

### Cenário 4: Tentar adicionar produto fora de estoque

```gherkin
  Cenário: Produto fora de estoque não pode ser adicionado ao carrinho
    Dado que o usuário está autenticado na plataforma
    E o usuário está na página de listagem de produtos
    E o produto "Produto Indisponível" está fora de estoque
    Quando o usuário visualiza a página do produto
    Então o botão "Add to cart" deve estar desabilitado
    E uma mensagem de indisponibilidade deve ser exibida
```

---

## 📝 Observações

- Cenários escritos em português seguindo o padrão Gherkin
- Implementação pode ser feita com Cucumber + Java ou similar
- Os cenários devem ser vinculados às user stories no JIRA (Zephyr Scale)
