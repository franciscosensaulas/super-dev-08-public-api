# Domínio: Farmácia

API REST para o domínio de farmácia. Cada par de alunos implementa dois CRUDs: um **simples** (entidade base) e um **avançado** (com relacionamento FK para o CRUD simples do mesmo par).

**Swagger (documentação interativa):** https://api.franciscosensaulas.com/swagger/farmacia

**Base URL:** `https://api.franciscosensaulas.com/api/v1/farmacia`

---

## Aluno 1

### CRUD Simples: Medicamentos

Cadastro de medicamentos disponíveis na farmácia.

**Rota base:** `/api/v1/farmacia/medicamentos`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/medicamentos` | Lista todos os medicamentos |
| `GET` | `/medicamentos/{id}` | Busca um medicamento pelo ID |
| `POST` | `/medicamentos` | Cadastra um novo medicamento |
| `PUT` | `/medicamentos/{id}` | Atualiza um medicamento existente |
| `DELETE` | `/medicamentos/{id}` | Remove um medicamento |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome do medicamento |
| `principioAtivo` | texto | sim | Princípio ativo (ex: Paracetamol) |

**Exemplo — POST `/medicamentos`:**
```json
{
  "nome": "Dipirona 500mg",
  "principioAtivo": "Metamizol Sódico"
}
```

**Exemplo — resposta:**
```json
{
  "id": 1,
  "nome": "Dipirona 500mg",
  "principioAtivo": "Metamizol Sódico"
}
```

---

### CRUD Avançado: Lotes *(FK → Medicamento)*

Registra os lotes de medicamentos em estoque.

**Rota base:** `/api/v1/farmacia/lotes`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/lotes` | Lista todos os lotes (inclui dados do medicamento) |
| `GET` | `/lotes/{id}` | Busca um lote pelo ID (inclui dados do medicamento) |
| `POST` | `/lotes` | Cadastra um novo lote |
| `PUT` | `/lotes/{id}` | Atualiza um lote existente |
| `DELETE` | `/lotes/{id}` | Remove um lote |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `dataValidade` | data/hora | sim | Data de validade (ISO 8601) |
| `quantidade` | número | sim | Quantidade de unidades no lote |
| `medicamentoId` | número | não | ID do medicamento relacionado |
| `medicamento` | objeto | — | Dados completos do medicamento (somente na resposta) |

**Exemplo — POST `/lotes`:**
```json
{
  "dataValidade": "2027-06-30T00:00:00",
  "quantidade": 200,
  "medicamentoId": 1
}
```

**Exemplo — resposta GET:**
```json
{
  "id": 1,
  "dataValidade": "2027-06-30T00:00:00",
  "quantidade": 200,
  "medicamentoId": 1,
  "medicamento": {
    "id": 1,
    "nome": "Dipirona 500mg",
    "principioAtivo": "Metamizol Sódico"
  }
}
```

> **Dica:** cadastre primeiro um medicamento e use o `id` retornado como `medicamentoId` ao cadastrar o lote.

---

## Aluno 2

### CRUD Simples: Categorias de Remédio

Categorias para classificar os remédios.

**Rota base:** `/api/v1/farmacia/categorias-remedio`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/categorias-remedio` | Lista todas as categorias |
| `GET` | `/categorias-remedio/{id}` | Busca uma categoria pelo ID |
| `POST` | `/categorias-remedio` | Cadastra uma nova categoria |
| `PUT` | `/categorias-remedio/{id}` | Atualiza uma categoria existente |
| `DELETE` | `/categorias-remedio/{id}` | Remove uma categoria |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome da categoria |
| `descricao` | texto | não | Descrição da categoria |

**Exemplo — POST `/categorias-remedio`:**
```json
{
  "nome": "Analgésico",
  "descricao": "Medicamentos para alívio de dor"
}
```

---

### CRUD Avançado: Remédios *(FK → Categoria de Remédio)*

Remédios disponíveis, classificados por categoria.

**Rota base:** `/api/v1/farmacia/remedios`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/remedios` | Lista todos os remédios (inclui dados da categoria) |
| `GET` | `/remedios/{id}` | Busca um remédio pelo ID (inclui dados da categoria) |
| `POST` | `/remedios` | Cadastra um novo remédio |
| `PUT` | `/remedios/{id}` | Atualiza um remédio existente |
| `DELETE` | `/remedios/{id}` | Remove um remédio |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome do remédio |
| `preco` | decimal | sim | Preço de venda |
| `categoriaId` | número | não | ID da categoria relacionada |
| `categoria` | objeto | — | Dados completos da categoria (somente na resposta) |

**Exemplo — POST `/remedios`:**
```json
{
  "nome": "Paracetamol 750mg",
  "preco": 12.90,
  "categoriaId": 1
}
```

---

## Aluno 3

### CRUD Simples: Fornecedores

Fornecedores que abastecem a farmácia.

**Rota base:** `/api/v1/farmacia/fornecedores`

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
| `nome` | texto | sim | Razão social do fornecedor |
| `cnpj` | texto | sim | CNPJ do fornecedor |

**Exemplo — POST `/fornecedores`:**
```json
{
  "nome": "Distribuidora Saúde Ltda",
  "cnpj": "12.345.678/0001-90"
}
```

---

### CRUD Avançado: Compras *(FK → Fornecedor)*

Registra as compras realizadas junto aos fornecedores.

**Rota base:** `/api/v1/farmacia/compras`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/compras` | Lista todas as compras (inclui dados do fornecedor) |
| `GET` | `/compras/{id}` | Busca uma compra pelo ID (inclui dados do fornecedor) |
| `POST` | `/compras` | Cadastra uma nova compra |
| `PUT` | `/compras/{id}` | Atualiza uma compra existente |
| `DELETE` | `/compras/{id}` | Remove uma compra |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `dataCompra` | data/hora | sim | Data da compra (ISO 8601) |
| `valorTotal` | decimal | sim | Valor total da compra |
| `fornecedorId` | número | não | ID do fornecedor relacionado |
| `fornecedor` | objeto | — | Dados completos do fornecedor (somente na resposta) |

**Exemplo — POST `/compras`:**
```json
{
  "dataCompra": "2026-04-01T10:00:00",
  "valorTotal": 3500.00,
  "fornecedorId": 1
}
```

---

## Como funciona o relacionamento (FK)

O CRUD avançado possui um campo `[entidade]Id` que aponta para o registro da entidade simples. Ao buscar (GET) registros do avançado, a API retorna automaticamente os dados completos da entidade relacionada dentro do campo `[entidade]` (objeto aninhado).

**Fluxo recomendado no front-end:**
1. Buscar lista do CRUD simples → ex: `GET /fornecedores`
2. Exibir num `<select>` para o usuário escolher
3. Enviar o `id` selecionado como `fornecedorId` no POST/PUT do avançado

---

## Códigos de resposta

| Código | Significado |
|--------|-------------|
| `200 OK` | Requisição bem-sucedida (GET) |
| `201 Created` | Recurso criado com sucesso (POST) |
| `204 No Content` | Atualização ou exclusão realizada (PUT / DELETE) |
| `404 Not Found` | Registro não encontrado |
