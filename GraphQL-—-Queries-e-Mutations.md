# GraphQL — Queries e Mutations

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

6) Avançar fase do plantio

```graphql
mutation AdvanceFasePlantio($input: AdvanceFasePlantioInput!) {
  advanceFasePlantio(input: $input) {
    id
    fase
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

Observação: use variáveis e o playground para testar com `Authorization` quando necessário.
