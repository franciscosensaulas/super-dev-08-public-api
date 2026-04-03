# Domínio: Locadora

API REST para o domínio de locadora de veículos. Cada aluno implementa dois CRUDs: um **simples** (entidade base) e um **avançado** (com relacionamento FK para o CRUD simples do mesmo aluno).

**Swagger (documentação interativa):** https://api.franciscosensaulas.com/swagger/locadora

**Base URL:** `https://api.franciscosensaulas.com/api/v1/locadora`

---

## Aluno 1

### CRUD Simples: Categorias

Categorias de veículos (Sedan, SUV, Hatch, Pickup, etc.).

**Rota base:** `/api/v1/locadora/categorias`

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
  "nome": "SUV",
  "descricao": "Veículos utilitários esportivos"
}
```

**Exemplo — resposta:**
```json
{
  "id": 1,
  "nome": "SUV",
  "descricao": "Veículos utilitários esportivos"
}
```

---

### CRUD Avançado: Veículos *(FK → Categoria)*

Veículos disponíveis para locação, cada um classificado com uma categoria.

**Rota base:** `/api/v1/locadora/veiculos`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/veiculos` | Lista todos os veículos (inclui dados da categoria) |
| `GET` | `/veiculos/{id}` | Busca um veículo pelo ID (inclui dados da categoria) |
| `POST` | `/veiculos` | Cadastra um novo veículo |
| `PUT` | `/veiculos/{id}` | Atualiza um veículo existente |
| `DELETE` | `/veiculos/{id}` | Remove um veículo |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `modelo` | texto | sim | Modelo do veículo |
| `ano` | número | sim | Ano de fabricação |
| `categoriaId` | número | não | ID da categoria relacionada |
| `categoria` | objeto | — | Dados completos da categoria (somente na resposta) |

**Exemplo — POST `/veiculos`:**
```json
{
  "modelo": "Tracker",
  "ano": 2024,
  "categoriaId": 1
}
```

**Exemplo — resposta GET:**
```json
{
  "id": 1,
  "modelo": "Tracker",
  "ano": 2024,
  "categoriaId": 1,
  "categoria": {
    "id": 1,
    "nome": "SUV",
    "descricao": "Veículos utilitários esportivos"
  }
}
```

> **Dica:** cadastre primeiro uma categoria e use o `id` retornado como `categoriaId` ao cadastrar o veículo.

---

## Aluno 2

### CRUD Simples: Marcas

Marcas de veículos cadastradas na locadora.

**Rota base:** `/api/v1/locadora/marcas`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/marcas` | Lista todas as marcas |
| `GET` | `/marcas/{id}` | Busca uma marca pelo ID |
| `POST` | `/marcas` | Cadastra uma nova marca |
| `PUT` | `/marcas/{id}` | Atualiza uma marca existente |
| `DELETE` | `/marcas/{id}` | Remove uma marca |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome da marca |
| `paisOrigem` | texto | sim | País de origem da marca |

**Exemplo — POST `/marcas`:**
```json
{
  "nome": "Toyota",
  "paisOrigem": "Japão"
}
```

**Exemplo — resposta:**
```json
{
  "id": 1,
  "nome": "Toyota",
  "paisOrigem": "Japão"
}
```

---

### CRUD Avançado: Modelos *(FK → Marca)*

Modelos de veículos, vinculados a uma marca.

**Rota base:** `/api/v1/locadora/modelos`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/modelos` | Lista todos os modelos (inclui dados da marca) |
| `GET` | `/modelos/{id}` | Busca um modelo pelo ID (inclui dados da marca) |
| `POST` | `/modelos` | Cadastra um novo modelo |
| `PUT` | `/modelos/{id}` | Atualiza um modelo existente |
| `DELETE` | `/modelos/{id}` | Remove um modelo |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome do modelo |
| `anoLancamento` | número | sim | Ano de lançamento do modelo |
| `marcaId` | número | não | ID da marca relacionada |
| `marca` | objeto | — | Dados completos da marca (somente na resposta) |

**Exemplo — POST `/modelos`:**
```json
{
  "nome": "Corolla",
  "anoLancamento": 2024,
  "marcaId": 1
}
```

**Exemplo — resposta GET:**
```json
{
  "id": 1,
  "nome": "Corolla",
  "anoLancamento": 2024,
  "marcaId": 1,
  "marca": {
    "id": 1,
    "nome": "Toyota",
    "paisOrigem": "Japão"
  }
}
```

> **Dica:** cadastre primeiro uma marca e use o `id` retornado como `marcaId` ao cadastrar o modelo.

---

## Aluno 3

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

**Exemplo — resposta:**
```json
{
  "id": 1,
  "nome": "Maria Silva",
  "cpf": "123.456.789-00"
}
```

---

### CRUD Avançado: Locações *(FK → Cliente)*

Registra as locações de veículos realizadas por clientes.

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

**Exemplo — resposta GET:**
```json
{
  "id": 1,
  "dataLocacao": "2026-04-01T00:00:00",
  "dataDevolucao": "2026-04-03T00:00:00",
  "clienteId": 1,
  "cliente": {
    "id": 1,
    "nome": "Maria Silva",
    "cpf": "123.456.789-00"
  }
}
```

> **Dica:** cadastre primeiro um cliente e use o `id` retornado como `clienteId` ao cadastrar a locação.

---

## Aluno 4

### CRUD Simples: Filiais

Filiais da locadora de veículos.

**Rota base:** `/api/v1/locadora/filiais`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/filiais` | Lista todas as filiais |
| `GET` | `/filiais/{id}` | Busca uma filial pelo ID |
| `POST` | `/filiais` | Cadastra uma nova filial |
| `PUT` | `/filiais/{id}` | Atualiza uma filial existente |
| `DELETE` | `/filiais/{id}` | Remove uma filial |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `nome` | texto | sim | Nome da filial |
| `endereco` | texto | sim | Endereço da filial |

**Exemplo — POST `/filiais`:**
```json
{
  "nome": "Filial Centro",
  "endereco": "Rua Principal, 100"
}
```

**Exemplo — resposta:**
```json
{
  "id": 1,
  "nome": "Filial Centro",
  "endereco": "Rua Principal, 100"
}
```

---

### CRUD Avançado: Reservas *(FK → Filial)*

Reservas de veículos, vinculadas a uma filial.

**Rota base:** `/api/v1/locadora/reservas`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/reservas` | Lista todas as reservas (inclui dados da filial) |
| `GET` | `/reservas/{id}` | Busca uma reserva pelo ID (inclui dados da filial) |
| `POST` | `/reservas` | Cadastra uma nova reserva |
| `PUT` | `/reservas/{id}` | Atualiza uma reserva existente |
| `DELETE` | `/reservas/{id}` | Remove uma reserva |

**Campos:**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `id` | número | — | Gerado automaticamente |
| `dataReserva` | data/hora | sim | Data da reserva (ISO 8601) |
| `dataRetirada` | data/hora | sim | Data prevista de retirada (ISO 8601) |
| `filialId` | número | não | ID da filial relacionada |
| `filial` | objeto | — | Dados completos da filial (somente na resposta) |

**Exemplo — POST `/reservas`:**
```json
{
  "dataReserva": "2026-04-01T00:00:00",
  "dataRetirada": "2026-04-05T00:00:00",
  "filialId": 1
}
```

**Exemplo — resposta GET:**
```json
{
  "id": 1,
  "dataReserva": "2026-04-01T00:00:00",
  "dataRetirada": "2026-04-05T00:00:00",
  "filialId": 1,
  "filial": {
    "id": 1,
    "nome": "Filial Centro",
    "endereco": "Rua Principal, 100"
  }
}
```

> **Dica:** cadastre primeiro uma filial e use o `id` retornado como `filialId` ao cadastrar a reserva.

---

## Como funciona o relacionamento (FK)

O CRUD avançado possui um campo `[entidade]Id` que aponta para o registro da entidade simples. Ao buscar (GET) registros do avançado, a API retorna automaticamente os dados completos da entidade relacionada dentro do campo `[entidade]` (objeto aninhado).

**Fluxo recomendado no front-end:**
1. Buscar lista do CRUD simples → ex: `GET /categorias`
2. Exibir num `<select>` para o usuário escolher
3. Enviar o `id` selecionado como `categoriaId` no POST/PUT do avançado

---

## Códigos de resposta

| Código | Significado |
|--------|-------------|
| `200 OK` | Requisição bem-sucedida (GET) |
| `201 Created` | Recurso criado com sucesso (POST) |
| `204 No Content` | Atualização ou exclusão realizada (PUT / DELETE) |
| `404 Not Found` | Registro não encontrado |
