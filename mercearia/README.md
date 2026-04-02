# Domínio: Mercearia

API REST para o domínio de mercearia. Cada par de alunos implementa dois CRUDs: um **simples** (entidade base) e um **avançado** (com relacionamento FK para o CRUD simples do mesmo par).

**Swagger (documentação interativa):** https://api.franciscosensaulas.com/swagger/mercearia

**Base URL:** `https://api.franciscosensaulas.com/api/v1/mercearia`

---

## Aluno 1

### CRUD Simples: Categorias

Categorias que organizam os produtos da mercearia.

**Rota base:** `/api/v1/mercearia/categorias`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/categorias` | Lista todas as categorias |
| `GET` | `/categorias/{id}` | Busca uma categoria pelo ID |
| `POST` | `/categorias` | Cadastra uma nova categoria |
| `PUT` | `/categorias/{id}` | Atualiza uma categoria existente |
| `DELETE` | `/categorias/{id}` | Remove uma categoria |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome da categoria |
| `descricao` | texto | não | Descrição da categoria |

**Exemplo — POST `/categorias`:**
```json
{
  "nome": "Laticínios",
  "descricao": "Leite, queijos e iogurtes"
}
```

**Exemplo — resposta:**
```json
{
  "id": 1,
  "nome": "Laticínios",
  "descricao": "Leite, queijos e iogurtes"
}
```

---

### CRUD Avançado: Itens *(FK → Categoria)*

Produtos disponíveis na mercearia, classificados por categoria.

**Rota base:** `/api/v1/mercearia/itens`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/itens` | Lista todos os itens (inclui dados da categoria) |
| `GET` | `/itens/{id}` | Busca um item pelo ID (inclui dados da categoria) |
| `POST` | `/itens` | Cadastra um novo item |
| `PUT` | `/itens/{id}` | Atualiza um item existente |
| `DELETE` | `/itens/{id}` | Remove um item |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome do produto |
| `preco` | decimal | sim | Preço de venda |
| `categoriaId` | número | não | ID da categoria relacionada |
| `categoria` | objeto | — | Dados completos da categoria (somente na resposta) |

**Exemplo — POST `/itens`:**
```json
{
  "nome": "Leite Integral 1L",
  "preco": 6.49,
  "categoriaId": 1
}
```

**Exemplo — resposta GET:**
```json
{
  "id": 1,
  "nome": "Leite Integral 1L",
  "preco": 6.49,
  "categoriaId": 1,
  "categoria": {
    "id": 1,
    "nome": "Laticínios",
    "descricao": "Leite, queijos e iogurtes"
  }
}
```

> **Dica:** cadastre primeiro uma categoria e use o `id` retornado como `categoriaId` ao cadastrar o item.

---

## Aluno 2

### CRUD Simples: Fornecedores

Fornecedores que abastecem a mercearia.

**Rota base:** `/api/v1/mercearia/fornecedores`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/fornecedores` | Lista todos os fornecedores |
| `GET` | `/fornecedores/{id}` | Busca um fornecedor pelo ID |
| `POST` | `/fornecedores` | Cadastra um novo fornecedor |
| `PUT` | `/fornecedores/{id}` | Atualiza um fornecedor existente |
| `DELETE` | `/fornecedores/{id}` | Remove um fornecedor |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome do fornecedor |
| `telefone` | texto | sim | Telefone de contato |

**Exemplo — POST `/fornecedores`:**
```json
{
  "nome": "Distribuidora Central",
  "telefone": "(41) 99999-0000"
}
```

---

### CRUD Avançado: Estoque *(FK → Fornecedor)*

Registros de estoque de produtos, vinculados ao fornecedor.

**Rota base:** `/api/v1/mercearia/estoques`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/estoques` | Lista todos os registros de estoque (inclui dados do fornecedor) |
| `GET` | `/estoques/{id}` | Busca um registro pelo ID (inclui dados do fornecedor) |
| `POST` | `/estoques` | Cadastra um novo registro de estoque |
| `PUT` | `/estoques/{id}` | Atualiza um registro existente |
| `DELETE` | `/estoques/{id}` | Remove um registro |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `produto` | texto | sim | Nome do produto em estoque |
| `quantidade` | número | sim | Quantidade disponível |
| `fornecedorId` | número | não | ID do fornecedor relacionado |
| `fornecedor` | objeto | — | Dados completos do fornecedor (somente na resposta) |

**Exemplo — POST `/estoques`:**
```json
{
  "produto": "Arroz Tipo 1 5kg",
  "quantidade": 150,
  "fornecedorId": 1
}
```

---

## Aluno 3

### CRUD Simples: Clientes

Clientes cadastrados na mercearia.

**Rota base:** `/api/v1/mercearia/clientes`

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
| `email` | texto | sim | E-mail do cliente |

**Exemplo — POST `/clientes`:**
```json
{
  "nome": "João Pereira",
  "email": "joao@email.com"
}
```

---

### CRUD Avançado: Pedidos *(FK → Cliente)*

Pedidos realizados pelos clientes na mercearia.

**Rota base:** `/api/v1/mercearia/pedidos`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/pedidos` | Lista todos os pedidos (inclui dados do cliente) |
| `GET` | `/pedidos/{id}` | Busca um pedido pelo ID (inclui dados do cliente) |
| `POST` | `/pedidos` | Cadastra um novo pedido |
| `PUT` | `/pedidos/{id}` | Atualiza um pedido existente |
| `DELETE` | `/pedidos/{id}` | Remove um pedido |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `dataPedido` | data/hora | sim | Data do pedido (ISO 8601) |
| `valorTotal` | decimal | sim | Valor total do pedido |
| `clienteId` | número | não | ID do cliente relacionado |
| `cliente` | objeto | — | Dados completos do cliente (somente na resposta) |

**Exemplo — POST `/pedidos`:**
```json
{
  "dataPedido": "2026-04-01T09:30:00",
  "valorTotal": 87.50,
  "clienteId": 1
}
```

**Exemplo — resposta GET:**
```json
{
  "id": 1,
  "dataPedido": "2026-04-01T09:30:00",
  "valorTotal": 87.50,
  "clienteId": 1,
  "cliente": {
    "id": 1,
    "nome": "João Pereira",
    "email": "joao@email.com"
  }
}
```

---

## Como funciona o relacionamento (FK)

O CRUD avançado possui um campo `[entidade]Id` que aponta para o registro da entidade simples. Ao buscar (GET) registros do avançado, a API retorna automaticamente os dados completos da entidade relacionada dentro do campo `[entidade]` (objeto aninhado).

**Fluxo recomendado no front-end:**
1. Buscar lista do CRUD simples → ex: `GET /clientes`
2. Exibir num `<select>` para o usuário escolher
3. Enviar o `id` selecionado como `clienteId` no POST/PUT do avançado

---

## Códigos de resposta

| Código | Significado |
|--------|-------------|
| `200 OK` | Requisição bem-sucedida (GET) |
| `201 Created` | Recurso criado com sucesso (POST) |
| `204 No Content` | Atualização ou exclusão realizada (PUT / DELETE) |
| `404 Not Found` | Registro não encontrado |
