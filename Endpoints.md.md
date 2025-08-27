
---

# 🔗 Endpoints da API

A aplicação expõe uma **API REST** para interação programática com os dados das contas bancárias.
Todos os endpoints estão sob o prefixo **`/api`**.

📖 A documentação interativa (**Swagger UI**) está disponível em:
👉 [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

---

## 📌 1. Listar Todas as Contas

* **Método:** `GET`
* **URL:** `/api/contas`

### Descrição

Retorna uma lista com todas as contas bancárias cadastradas e seus respetivos históricos de transações.

### Corpo do Pedido

Nenhum.

### ✅ Resposta de Sucesso (200 OK)

```json
[
  {
    "nome_titular": "Leandro Teixeira",
    "id": 1,
    "saldo": 150.50,
    "data_criacao": "2025-08-27T10:00:00.000Z",
    "transacoes": [
      {
        "tipo": "deposito",
        "valor": 200.0,
        "id": 1,
        "conta_id": 1,
        "data_transacao": "2025-08-27T10:05:00.000Z"
      }
    ]
  }
]
```

---

## 📌 2. Criar Nova Conta

* **Método:** `POST`
* **URL:** `/api/contas`

### Descrição

Cria uma nova conta bancária com saldo inicial 0.

### Corpo do Pedido (JSON)

```json
{
  "nome_titular": "Leandro Teixeira"
}
```

### ✅ Resposta de Sucesso (201 Created)

```json
{
  "nome_titular": "Leandro Teixeira",
  "id": 2,
  "saldo": 0.0,
  "data_criacao": "2025-08-27T11:00:00.000Z",
  "transacoes": []
}
```

---

## 📌 3. Consultar Detalhes de uma Conta

* **Método:** `GET`
* **URL:** `/api/contas/{conta_id}`

### Descrição

Retorna os detalhes de uma conta específica.

### Parâmetros da URL

* `conta_id` (**inteiro, obrigatório**) → ID da conta.

### ✅ Resposta de Sucesso (200 OK)

```json
{
  "nome_titular": "Leandro Teixeira",
  "id": 1,
  "saldo": 150.50,
  "data_criacao": "2025-08-27T10:00:00.000Z",
  "transacoes": [...]
}
```

### ❌ Resposta de Erro (404 Not Found)

```json
{
  "detail": "Conta não encontrada"
}
```

---

## 📌 4. Atualizar Nome do Titular

* **Método:** `PUT`
* **URL:** `/api/contas/{conta_id}`

### Descrição

Atualiza o nome do titular de uma conta.

### Corpo do Pedido (JSON)

```json
{
  "nome_titular": "Novo Nome do Titular"
}
```

### ✅ Resposta de Sucesso (200 OK)

```json
{
  "nome_titular": "Novo Nome do Titular",
  "id": 1,
  "saldo": 150.50,
  "data_criacao": "2025-08-27T10:00:00.000Z",
  "transacoes": [...]
}
```

---

## 📌 5. Realizar Depósito

* **Método:** `POST`
* **URL:** `/api/contas/{conta_id}/deposito`

### Descrição

Adiciona saldo a uma conta existente.

### Corpo do Pedido (JSON)

```json
{
  "valor": 200.0
}
```

### ✅ Resposta de Sucesso (200 OK)

```json
{
  "mensagem": "Depósito realizado com sucesso.",
  "saldo_atual": 350.50
}
```

---

## 📌 6. Realizar Saque

* **Método:** `POST`
* **URL:** `/api/contas/{conta_id}/saque`

### Descrição

Remove saldo de uma conta existente.

### Corpo do Pedido (JSON)

```json
{
  "valor": 100.0
}
```

### ✅ Resposta de Sucesso (200 OK)

```json
{
  "mensagem": "Saque realizado com sucesso.",
  "saldo_atual": 250.50
}
```

### ❌ Resposta de Erro (400 Bad Request)

```json
{
  "detail": "Saldo insuficiente."
}
```

---

## 📌 7. Excluir Conta

* **Método:** `DELETE`
* **URL:** `/api/contas/{conta_id}`

### Descrição

Remove permanentemente uma conta e todo o seu histórico de transações.

### ✅ Resposta de Sucesso (200 OK)

```json
{
  "mensagem": "Conta removida com sucesso."
}
```

### ❌ Resposta de Erro (404 Not Found)

```json
{
  "detail": "Conta não encontrada"
}
```

---

✅ Agora você tem o **guia completo de endpoints da API** em Markdown, pronto para o Wiki.

Quer que eu prepare também um **Endpoints da Interface Web** (rotas que retornam HTML renderizado com Jinja2) para complementar o Wiki?
