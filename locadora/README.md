# Domínio: Locadora

API REST para o domínio de locadora de filmes e séries. Cada par de alunos implementa dois CRUDs: um **simples** (entidade base) e um **avançado** (com relacionamento FK para o CRUD simples do mesmo par).

**Swagger (documentação interativa):** https://api.franciscosensaulas.com/swagger/locadora

**Base URL:** `https://api.franciscosensaulas.com/api/v1/locadora`

---

## Aluno 1

### CRUD Simples: Gêneros

Gêneros cinematográficos (Ação, Comédia, Drama, etc.).

**Rota base:** `/api/v1/locadora/generos`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/generos` | Lista todos os gêneros |
| `GET` | `/generos/{id}` | Busca um gênero pelo ID |
| `POST` | `/generos` | Cadastra um novo gênero |
| `PUT` | `/generos/{id}` | Atualiza um gênero existente |
| `DELETE` | `/generos/{id}` | Remove um gênero |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome do gênero |
| `descricao` | texto | não | Descrição do gênero |

**Exemplo — POST `/generos`:**
```json
{
  "nome": "Ação",
  "descricao": "Filmes com cenas de luta e aventura"
}
```

**Exemplo — resposta:**
```json
{
  "id": 1,
  "nome": "Ação",
  "descricao": "Filmes com cenas de luta e aventura"
}
```

---

### CRUD Avançado: Filmes *(FK → Gênero)*

Catálogo de filmes, cada um classificado com um gênero.

**Rota base:** `/api/v1/locadora/filmes`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/filmes` | Lista todos os filmes (inclui dados do gênero) |
| `GET` | `/filmes/{id}` | Busca um filme pelo ID (inclui dados do gênero) |
| `POST` | `/filmes` | Cadastra um novo filme |
| `PUT` | `/filmes/{id}` | Atualiza um filme existente |
| `DELETE` | `/filmes/{id}` | Remove um filme |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `titulo` | texto | sim | Título do filme |
| `ano` | número | sim | Ano de lançamento |
| `generoId` | número | não | ID do gênero relacionado |
| `genero` | objeto | — | Dados completos do gênero (somente na resposta) |

**Exemplo — POST `/filmes`:**
```json
{
  "titulo": "Matrix",
  "ano": 1999,
  "generoId": 1
}
```

**Exemplo — resposta GET:**
```json
{
  "id": 1,
  "titulo": "Matrix",
  "ano": 1999,
  "generoId": 1,
  "genero": {
    "id": 1,
    "nome": "Ação",
    "descricao": "Filmes com cenas de luta e aventura"
  }
}
```

> **Dica:** cadastre primeiro um gênero e use o `id` retornado como `generoId` ao cadastrar o filme.

---

## Aluno 2

### CRUD Simples: Clientes

Clientes cadastrados na locadora.

**Rota base:** `/api/v1/locadora/clientes`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/clientes` | Lista todos os clientes |
| `GET` | `/clientes/{id}` | Busca um cliente pelo ID |
| `POST` | `/clientes` | Cadastra um novo cliente |
| `PUT` | `/clientes/{id}` | Atualiza um cliente existente |
| `DELETE` | `/clientes/{id}` | Remove um cliente |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome completo do cliente |
| `cpf` | texto | sim | CPF do cliente |

**Exemplo — POST `/clientes`:**
```json
{
  "nome": "Maria Silva",
  "cpf": "123.456.789-00"
}
```

---

### CRUD Avançado: Locações *(FK → Cliente)*

Registra as locações realizadas por clientes.

**Rota base:** `/api/v1/locadora/locacoes`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/locacoes` | Lista todas as locações (inclui dados do cliente) |
| `GET` | `/locacoes/{id}` | Busca uma locação pelo ID (inclui dados do cliente) |
| `POST` | `/locacoes` | Cadastra uma nova locação |
| `PUT` | `/locacoes/{id}` | Atualiza uma locação existente |
| `DELETE` | `/locacoes/{id}` | Remove uma locação |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `dataLocacao` | data/hora | sim | Data de início da locação (ISO 8601) |
| `dataDevolucao` | data/hora | sim | Data prevista de devolução (ISO 8601) |
| `clienteId` | número | não | ID do cliente relacionado |
| `cliente` | objeto | — | Dados completos do cliente (somente na resposta) |

**Exemplo — POST `/locacoes`:**
```json
{
  "dataLocacao": "2026-04-01T14:00:00",
  "dataDevolucao": "2026-04-03T14:00:00",
  "clienteId": 1
}
```

---

## Aluno 3

### CRUD Simples: Planos

Planos de assinatura disponíveis na locadora.

**Rota base:** `/api/v1/locadora/planos`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/planos` | Lista todos os planos |
| `GET` | `/planos/{id}` | Busca um plano pelo ID |
| `POST` | `/planos` | Cadastra um novo plano |
| `PUT` | `/planos/{id}` | Atualiza um plano existente |
| `DELETE` | `/planos/{id}` | Remove um plano |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome do plano (ex: Básico, Premium) |
| `preco` | decimal | sim | Preço mensal do plano |

**Exemplo — POST `/planos`:**
```json
{
  "nome": "Premium",
  "preco": 39.90
}
```

---

### CRUD Avançado: Assinaturas *(FK → Plano)*

Assinaturas ativas, vinculadas a um plano.

**Rota base:** `/api/v1/locadora/assinaturas`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/assinaturas` | Lista todas as assinaturas (inclui dados do plano) |
| `GET` | `/assinaturas/{id}` | Busca uma assinatura pelo ID (inclui dados do plano) |
| `POST` | `/assinaturas` | Cadastra uma nova assinatura |
| `PUT` | `/assinaturas/{id}` | Atualiza uma assinatura existente |
| `DELETE` | `/assinaturas/{id}` | Remove uma assinatura |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `dataInicio` | data/hora | sim | Data de início da assinatura (ISO 8601) |
| `dataFim` | data/hora | sim | Data de encerramento (ISO 8601) |
| `planoId` | número | não | ID do plano relacionado |
| `plano` | objeto | — | Dados completos do plano (somente na resposta) |

**Exemplo — POST `/assinaturas`:**
```json
{
  "dataInicio": "2026-04-01T00:00:00",
  "dataFim": "2027-04-01T00:00:00",
  "planoId": 1
}
```

---

## Aluno 4

### CRUD Simples: Atores

Atores registrados no catálogo da locadora.

**Rota base:** `/api/v1/locadora/atores`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/atores` | Lista todos os atores |
| `GET` | `/atores/{id}` | Busca um ator pelo ID |
| `POST` | `/atores` | Cadastra um novo ator |
| `PUT` | `/atores/{id}` | Atualiza um ator existente |
| `DELETE` | `/atores/{id}` | Remove um ator |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome do ator |
| `nacionalidade` | texto | sim | País de origem |

**Exemplo — POST `/atores`:**
```json
{
  "nome": "Keanu Reeves",
  "nacionalidade": "Canadense"
}
```

---

### CRUD Avançado: Séries *(FK → Ator Principal)*

Séries do catálogo, com indicação do ator principal.

**Rota base:** `/api/v1/locadora/series`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/series` | Lista todas as séries (inclui dados do ator principal) |
| `GET` | `/series/{id}` | Busca uma série pelo ID (inclui dados do ator principal) |
| `POST` | `/series` | Cadastra uma nova série |
| `PUT` | `/series/{id}` | Atualiza uma série existente |
| `DELETE` | `/series/{id}` | Remove uma série |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `titulo` | texto | sim | Título da série |
| `temporadas` | número | sim | Número de temporadas |
| `atorPrincipalId` | número | não | ID do ator principal relacionado |
| `atorPrincipal` | objeto | — | Dados completos do ator (somente na resposta) |

**Exemplo — POST `/series`:**
```json
{
  "titulo": "Breaking Bad",
  "temporadas": 5,
  "atorPrincipalId": 1
}
```

---

## Como funciona o relacionamento (FK)

O CRUD avançado possui um campo `[entidade]Id` que aponta para o registro da entidade simples. Ao buscar (GET) registros do avançado, a API retorna automaticamente os dados completos da entidade relacionada dentro do campo `[entidade]` (objeto aninhado).

**Fluxo recomendado no front-end:**
1. Buscar lista do CRUD simples → ex: `GET /generos`
2. Exibir num `<select>` para o usuário escolher
3. Enviar o `id` selecionado como `generoId` no POST/PUT do avançado

---

## Códigos de resposta

| Código | Significado |
|--------|-------------|
| `200 OK` | Requisição bem-sucedida (GET) |
| `201 Created` | Recurso criado com sucesso (POST) |
| `204 No Content` | Atualização ou exclusão realizada (PUT / DELETE) |
| `404 Not Found` | Registro não encontrado |
