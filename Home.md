# 📘 Documentação — Zendule
Esta documentação descreve como utilizar cada um dos endpoints disponíveis com exemplos.

## 🔧 Endpoints

**⚠️ Obersvação:** _A documentação foi elaborada apenas para o **User Service**, pois o Email Service atua exclusivamente como um consumidor de mensagens — sua responsabilidade é apenas receber os dados do usuário e enviar o e-mail de boas-vindas. Como não há interação direta do usuário final com o microsserviço de e-mail, não há necessidade de expor sua API._

### ➕ Criar usuário
Cria um novo usuário no sistema com nome e e-mail, retornando os dados do usuário criado com status `ACTIVE`.

**Método:** `POST`  
**Endpoint:** `/create`  
```bash 
http://localhost:8081/create
```  
**Body:**
```json
{
    "name": "user",
    "email": "user@gmail.com"
}
```  
**Response:**
```json
{
    "userId": "e104f8e4-ea28-467e-8237-8c85e18297df",
    "name": "user",
    "email": "user@gmail.com",
    "created": "01-05-2025 18:10:14",
    "updated": null,
    "userStatus": "ACTIVE"
}
```

### 📄 Obter Dados de um Usuário
Busca os dados de um usuário específico com base no `userId`, retornando as informações completas do usuário.

**Método:** `GET`  
**Endpoint:** `/{userId}`
```bash 
http://localhost:8081/e104f8e4-ea28-467e-8237-8c85e18297df
```  
**Response:**
```json
{
    "userId": "e104f8e4-ea28-467e-8237-8c85e18297df",
    "name": "user",
    "email": "user@gmail.com",
    "created": "01-05-2025 18:10:14",
    "updated": null,
    "userStatus": "ACTIVE"
}
```

### 📋 Listar Todos os Usuários
Retorna uma lista paginada com todos os usuários cadastrados no sistema.

**Método:** `GET`  
**Endpoint:** `/all`
```bash 
http://localhost:8081/all
```  
**Body:**
```json
{
  "page": 0,
  "size": 10,
  "sort": "name"
}
```  
**Response:**
```json
{
    "content": [
        {
            "userId": "e104f8e4-ea28-467e-8237-8c85e18297df",
            "name": "userUpdateExemplo",
            "email": "user@gmail.com",
            "created": "01-05-2025 18:10:14",
            "updated": "01-05-2025 18:12:10",
            "userStatus": "ACTIVE"
        }
    ],
    "pageable": {
        "pageNumber": 0,
        "pageSize": 10,
        "sort": {
            "empty": false,
            "sorted": true,
            "unsorted": false
        },
        "offset": 0,
        "paged": true,
        "unpaged": false
    },
    "last": true,
    "totalElements": 1,
    "totalPages": 1,
    "size": 10,
    "number": 0,
    "sort": {
        "empty": false,
        "sorted": true,
        "unsorted": false
    },
    "numberOfElements": 1,
    "first": true,
    "empty": false
}
```

### 🔁 Atualizar Dados de um Usuário
Atualiza o `name` e/ou `email` de um usuário existente com base no `userId`.

**Método:** `PUT`  
**Endpoint:** `/update/{userId}`
```bash 
http://localhost:8081/update/e104f8e4-ea28-467e-8237-8c85e18297df
```
**Body:**
```json
{
    "name": "userUpdateExemplo"
}
``` 
**Response:**
```json
{
    "userId": "e104f8e4-ea28-467e-8237-8c85e18297df",
    "name": "userUpdateExemplo",
    "email": "user@gmail.com",
    "created": "01-05-2025 18:10:14",
    "updated": "01-05-2025 18:12:10",
    "userStatus": "ACTIVE"
}
```

### ❌ Desativar Usuário
Altera o status de um usuário para `INACTIVE`, efetivamente desativando-o no sistema.

**Método:** `DEL`  
**Endpoint:** `/deactivate/{userId}`
```bash 
http://localhost:8081/deactivate/e104f8e4-ea28-467e-8237-8c85e18297df
```  
**Response:**
```json
{
    "userId": "e104f8e4-ea28-467e-8237-8c85e18297df",
    "name": "userUpdateExemplo",
    "email": "user@gmail.com",
    "created": "01-05-2025 18:10:14",
    "updated": "01-05-2025 18:12:10",
    "userStatus": "INACTIVE"
}
```