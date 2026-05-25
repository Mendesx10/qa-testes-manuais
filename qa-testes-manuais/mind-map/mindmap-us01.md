# Mind Map — US-01: Login de usuário

> Representação textual do mind-map criado para mapear os cenários de teste da funcionalidade de Login.

---

```
LOGIN
│
├── ✅ Cenários positivos (happy path)
│   ├── Login com credenciais válidas
│   ├── Redirecionamento correto após login
│   └── Manter sessão ativa durante uso
│
├── ❌ Cenários negativos
│   ├── E-mail inválido (sem @, sem domínio)
│   ├── Senha incorreta
│   ├── Campos em branco
│   │   ├── E-mail vazio
│   │   ├── Senha vazia
│   │   └── Ambos vazios
│   ├── Credenciais de usuário inexistente
│   └── SQL Injection / XSS no campo e-mail
│
├── 🔒 Segurança
│   ├── Bloqueio após 5 tentativas incorretas
│   ├── Mensagem de erro genérica (não revela qual campo está errado)
│   ├── Senha não exibida em texto claro
│   └── Expiração de sessão (60 min inatividade)
│
├── 📱 Responsividade
│   ├── Layout em mobile
│   ├── Layout em tablet
│   └── Layout em desktop
│
└── ♿ Acessibilidade
    ├── Navegação por teclado (Tab / Enter)
    ├── Leitores de tela (labels nos inputs)
    └── Contraste adequado dos campos
```

---

## Legenda

| Símbolo | Significado |
|---|---|
| ✅ | Cenário de sucesso |
| ❌ | Cenário de falha / erro |
| 🔒 | Cenário de segurança |
| 📱 | Cenário de responsividade |
| ♿ | Cenário de acessibilidade |

---

> 💡 **Ferramenta sugerida para visualização:** XMind, MindMup ou Miro.
> Importe os tópicos acima e organize como mapa visual para incluir no repositório.
