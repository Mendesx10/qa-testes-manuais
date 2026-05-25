# User Stories — SwagLabs Shopping

---

## US-01 — Login de usuário

**Épico:** EP-01 — Autenticação e acesso do usuário

### Narrativa
> Como **cliente**, desejo realizar **login na plataforma** com meu e-mail e senha,
> pois preciso acessar minha conta para visualizar meus pedidos e realizar compras.

### Atores
- Cliente (usuário final)

### Pré-condições
- O usuário deve estar cadastrado na plataforma

### Interfaces / Fluxos
1. Usuário acessa a página de login (`/login`)
2. Preenche e-mail e senha
3. Clica em "Entrar"
4. Sistema valida as credenciais
5. Redireciona para a página inicial autenticada

### Dados
- E-mail: formato válido (ex: usuario@email.com)
- Senha: mínimo 8 caracteres

### Regras de negócio
- Após 5 tentativas incorretas, a conta deve ser bloqueada por 30 minutos
- A sessão deve expirar após 60 minutos de inatividade
- O sistema não deve exibir qual campo está incorreto (e-mail ou senha) por segurança

### Critérios de aceite

- [ ] O usuário consegue fazer login com credenciais válidas
- [ ] O sistema exibe mensagem de erro genérica para credenciais inválidas
- [ ] O usuário é redirecionado para a home após login bem-sucedido
- [ ] O sistema bloqueia a conta após 5 tentativas incorretas
- [ ] A sessão expira após 60 minutos de inatividade

---

## US-02 — Adicionar produto ao carrinho

**Épico:** EP-03 — Carrinho de compras

### Narrativa
> Como **cliente**, desejo **adicionar produtos ao carrinho de compras**,
> pois quero selecionar múltiplos itens antes de finalizar minha compra de uma só vez.

### Atores
- Cliente autenticado

### Pré-condições
- O usuário deve estar logado
- O produto deve estar disponível em estoque

### Interfaces / Fluxos
1. Usuário acessa a listagem de produtos (`/products`)
2. Clica em um produto para ver os detalhes
3. Clica no botão "Adicionar ao carrinho"
4. Sistema exibe feedback visual (badge no ícone do carrinho)
5. Usuário pode continuar comprando ou ir ao carrinho

### Dados
- ID do produto
- Quantidade (mínimo 1, máximo 99)

### Regras de negócio
- Não é possível adicionar produto fora de estoque
- O carrinho deve persistir durante a sessão do usuário
- O mesmo produto adicionado duas vezes deve somar a quantidade, não duplicar o item

### Critérios de aceite

- [ ] O botão "Adicionar ao carrinho" está visível e clicável na página do produto
- [ ] O badge do carrinho é atualizado com a quantidade correta após adição
- [ ] Produtos fora de estoque exibem botão desabilitado
- [ ] Ao adicionar o mesmo produto duas vezes, a quantidade é incrementada
- [ ] Os itens do carrinho persistem ao navegar entre páginas
