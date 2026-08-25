# API de Produtos

API RESTful simples em Node.js + Express para o recurso `produto`, com dados mantidos em memória.

## Rodar localmente

```bash
npm install
npm start
```

A API sobe em `http://localhost:3000`.

## Rotas

| Método | Rota            | Descrição                     |
|--------|-----------------|--------------------------------|
| GET    | /produtos       | Lista todos os produtos        |
| GET    | /produtos/:id   | Retorna um produto específico  |
| POST   | /produtos       | Cria um novo produto           |
| PUT    | /produtos/:id   | Atualiza um produto existente  |
| DELETE | /produtos/:id   | Remove um produto              |

## Deploy no Render

Veja o passo a passo completo na conversa com o assistente ou no arquivo `postman/`.
