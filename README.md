# APIs REST — Projetos de Aula

Este repositório reúne os projetos de API REST desenvolvidos pelos alunos, organizados por grupo e domínio. Cada grupo é responsável por implementar os CRUDs do seu sistema e as páginas de frontend indicadas abaixo.

---

## Grupos e Domínios

### Grupo 1 — Sistema de Oficina Mecânica

**Integrantes:** Lorenzo, José, Guilherme, Williams

**Documentação do domínio:** [mecanica/README.md](./mecanica/README.md)

**Swagger:** [/api/mecanica](https://api.franciscosensaulas.com/swagger/mecanica)

---

### Grupo 2 — Sistema de Locadora de Veículos

**Integrantes:** Letícia, Vinicius, Ademir, Vinicius

**Documentação do domínio:** [locadora/README.md](./locadora/README.md)

**Swagger:** [/api/locadora](https://api.franciscosensaulas.com/swagger/locadora)

---

### Grupo 3 — Sistema de Farmácia

**Integrantes:** Luan, Augusto, Alexandre

**Documentação do domínio:** [farmacia/README.md](./farmacia/README.md)

**Swagger:** [/api/farmacia](https://api.franciscosensaulas.com/swagger/farmacia)

---

### Grupo 4 — Sistema de Mercado / Mercearia

**Integrantes:** Jean, Yann, Leonardo

**Documentação do domínio:** [mercearia/README.md](./mercearia/README.md)

**Swagger:** [/api/mercearia](https://api.franciscosensaulas.com/swagger/mercearia)

---

## Requisitos de Frontend

Todos os grupos devem implementar as páginas abaixo. O CSS pode ser gerado com auxílio de IA, mas deve obrigatoriamente oferecer **tema dark e tema light**, com alternância entre os dois.

---

### Página de Login (`login.html`)

Crie uma página de login com os seguintes requisitos:

- Campo de **e-mail**
- Campo de **senha**
- Botão de **entrar**
- Link para a página **Esqueceu a senha?**

**Credenciais válidas para teste:**

| Campo | Valor |
|-------|-------|
| E-mail | `batatinha@gmail.com` |
| Senha | `12345` |

**Comportamento esperado:**
- Ao inserir as credenciais corretas, redirecionar o usuário para `home.html`
- Exibir mensagem de erro para credenciais inválidas

---

### Página Esqueceu a Senha (`esqueceu-senha.html`)

Crie uma página de recuperação/redefinição de senha com os seguintes campos:

- **E-mail** — valor esperado: `batatinha@gmail.com`
- **CPF** — valor esperado: `123.456.789-10`
- **Nova senha**
- **Confirmação de senha**

**Validações obrigatórias:**
- A **nova senha** e a **confirmação de senha** devem ser idênticas
- A **nova senha** não pode ser igual à senha atual (`12345`)
- Exibir mensagens de erro claras para cada validação

---

### CSS — Tema Dark e Light

- O CSS poderá ser gerado com auxílio de IA
- É obrigatório implementar **tema escuro (dark)** e **tema claro (light)**
- O usuário deve conseguir alternar entre os temas (ex: botão ou toggle na página)
- Os dois temas devem ser aplicados em todas as páginas do projeto
