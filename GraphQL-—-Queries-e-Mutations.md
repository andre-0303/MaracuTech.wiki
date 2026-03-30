Observação: operações autenticadas exigem o header:

```
Authorization: Bearer <token>
```

1) Login

```graphql
mutation Login($email: String!, $password: String!) {
  login(email: $email, password: $password) {
    accessToken
  }
}
```

**Resposta:**

```json
{
  "data": {
    "login": {
      "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
  }
}
```

**Ver dados do produtor com seus clientes:**
```
query {
  me {
    id
    nome
    email
    clientes {
      id
      nome
      email
    }
  }
}
```

2) Criar Cliente

```graphql
mutation CreateCliente($input: CreateClienteInput!) {
  createCliente(input: $input) {
    id
    nome
    email
    telefone
    ativo
    createdAt
  }
}
```
#### Listar Clientes

```graphql
query ListClientes {
  listClientes {
    id
    nome
    email
    telefone
    ativo
    createdAt
  }
}
```

#### Listar Clientes com Filtros (Futuro)

```graphql
query ListClientesFiltrados {
  listClientes(nome: "João", ativo: true) {
    id
    nome
    email
  }
}
```

3) Criar Talhão

```graphql
mutation CreateTalhao($input: CreateTalhaoInput!) {
  createTalhao(input: $input) {
    id
    clienteId
    nome
    area
    localizacao
    ativo
    createdAt
  }
}
```
Variables:

```json
{
  "input": {
    "clienteId": "ID_DO_CLIENTE",
    "nome": "Talhão A1",
    "area": 2.5,
    "localizacao": "Sítio Bela Vista"
  }
}
```

HTTP Header (Playground / Apollo):

```json
{
  "Authorization": "Bearer <seu-token-aqui>"
}
```

4) Listar Talhões por cliente

```graphql
query ListTalhoes($clienteId: String!, $ativo: Boolean) {
  listTalhoes(clienteId: $clienteId, ativo: $ativo) {
    id
    clienteId
    nome
    area
    localizacao
    ativo
    createdAt
    plantios {
      id
      cultura
      dataPlantio
      fase
    }
  }
}
```
Variables:

```json
{
  "clienteId": "ID_DO_CLIENTE",
  "ativo": true
}
```

5) Criar Plantio

```graphql
mutation CreatePlantio($input: CreatePlantioInput!) {
  createPlantio(input: $input) {
    id
    cultura
    dataPlantio
    fase
  }
}
```
Variables:

```json
{
  "input": {
    "talhaoId": "ID_DO_TALHAO",
    "clienteId": "ID_DO_CLIENTE",
    "variedade": "Maracujá Roxo",
    "dataPlantio": "2025-01-15",
    "quantidadeMudas": 200
  }
}
```

6) Avançar fase do plantio

```graphql
mutation AdvanceFasePlantio($input: AdvanceFasePlantioInput!) {
  advanceFasePlantio(input: $input) {
    id
    fase
  }
}
```
Variables:

```json
{
  "input": {
    "talhaoId": "ID_DO_CLIENTE",
    "clienteId": "ID_DO_CLIENTE",
    "plantioId": "ID_DO_PLANTIO",
    "novaFase": "DESENVOLVIMENTO"
  }
}
```

7) Registrar colheita

```graphql
mutation RegisterColheita($input: RegisterColheitaInput!) {
  registerColheita(input: $input) {
    id
    data
    quantidade
  }
}
```

8) Listar colheitas por plantio

```graphql
query ListColheitas($plantioId: String!) {
  listColheitas(plantioId: $plantioId) {
    id
    data
    quantidade
  }
}
```
Variables:

```json
{
 { "plantioId": "ID_DO_PLANTIO" }
}

Observação: use variáveis e o playground para testar com `Authorization` quando necessário.
