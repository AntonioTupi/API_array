# API de Produtos

Projeto didático de uma API REST feita com Node.js e Express. Os produtos são mantidos em um array em memória, sem banco de dados.

## Requisitos

- Node.js e npm instalados

## Como executar

No terminal, na pasta do projeto:

```bash
npm install
node app.js
```

O servidor fica disponível em `http://localhost:3000`. Para encerrá-lo, use `Ctrl+C`.

> Os dados iniciais estão em `produtos.js`. Produtos criados, atualizados ou removidos só permanecem enquanto o processo está em execução; ao reiniciar o servidor, o array volta aos dados definidos nesse arquivo.

## Modelo de produto

Cada produto tem os seguintes campos:

| Campo | Tipo esperado | Descrição |
| --- | --- | --- |
| `id` | número inteiro | Identificador do produto, atribuído pela API na criação |
| `nome` | texto | Nome do produto |
| `preco` | número | Preço |
| `estoque` | número inteiro | Quantidade disponível |
| `categoria` | texto | Categoria do produto |

O array inicial contém três produtos da categoria `Informatica`.

## Rotas

Todas as respostas usam JSON.

| Método | Caminho | Descrição | Respostas principais |
| --- | --- | --- | --- |
| `GET` | `/produtos` | Lista todos os produtos | `200 OK` |
| `GET` | `/produtos/categoria/:categoria` | Lista produtos da categoria informada | `200 OK` ou `404 Not Found` |
| `GET` | `/produtos/:id` | Busca um produto pelo ID | `200 OK` ou `404 Not Found` |
| `POST` | `/produtos` | Cria um produto | `201 Created` ou `400 Bad Request` |
| `PUT` | `/produtos/:id` | Substitui os dados de um produto | `200 OK`, `400 Bad Request` ou `404 Not Found` |
| `DELETE` | `/produtos/:id` | Remove um produto | `200 OK` ou `404 Not Found` |

### Exemplos de uso

Listar todos os produtos:

```http
GET http://localhost:3000/produtos
```

Filtrar por categoria (a comparação não diferencia maiúsculas de minúsculas):

```http
GET http://localhost:3000/produtos/categoria/informatica
```

Buscar pelo ID:

```http
GET http://localhost:3000/produtos/1
```

Criar um produto — envie todos os campos, exceto `id`, que é atribuído pela API:

```http
POST http://localhost:3000/produtos
Content-Type: application/json

{
  "nome": "Monitor",
  "preco": 899.9,
  "estoque": 12,
  "categoria": "Informatica"
}
```

Atualizar um produto — `PUT` substitui o produto e exige novamente todos os campos:

```http
PUT http://localhost:3000/produtos/1
Content-Type: application/json

{
  "nome": "Notebook atualizado",
  "preco": 3799.9,
  "estoque": 8,
  "categoria": "Informatica"
}
```

Remover um produto:

```http
DELETE http://localhost:3000/produtos/1
```

## Validações e observações

- O corpo das requisições `POST` e `PUT` deve ser JSON e conter `nome`, `preco`, `estoque` e `categoria`.
- A API converte `preco` para número decimal e `estoque` para inteiro. O código verifica se os campos foram enviados, mas não valida se os valores convertidos são números válidos nem se preço e estoque são positivos.
- Uma categoria sem resultados ou um ID inexistente retorna `404` com uma mensagem em JSON.
- A atribuição de ID na criação usa o tamanho atual do array mais um. Depois de exclusões, essa estratégia pode gerar um ID que já existe.
- O script `npm test` ainda não executa testes: está configurado como um comando de exemplo que termina com erro.

## Tecnologias e conceitos

- Node.js com módulos ES (`import`/`export`)
- Express e middleware `express.json()`
- Rotas HTTP e operações CRUD
- Arrays e métodos `filter`, `find`, `findIndex` e `splice`
- Parâmetros de rota, leitura de corpo JSON e códigos de status HTTP
