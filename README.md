# Baozi Store — API REST

Trabalho de **Desenvolvimento Web Back-End** (UNINTER). Uma API REST para a Baozi Store, uma lojinha de pão chinês, com controle de clientes, produtos e pedidos.

**Tecnologias:** Java 17+, Spring Boot 3, Spring Data JPA, MySQL (ou H2), Maven

## Estrutura (MVC)

```
src/main/java/com/baozistore/
├── BaoziStoreApplication.java
├── model/        → Cliente, Produto, Pedido (entidades JPA)
├── repository/   → ClienteRepository, ProdutoRepository, PedidoRepository
└── controller/   → ClienteController, ProdutoController, PedidoController
```

## Entidades

| Entidade | Campos |
|---|---|
| Produto | id (Long), nome (String), preco (BigDecimal), estoque (Boolean) |
| Cliente | id (Long), nome (String), clienteDesde (LocalDate) |
| Pedido | id (Long), clienteId (Long), produtoId (Long), quantidade (Integer) |

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| POST | /clientes | Cria cliente |
| GET | /clientes | Lista clientes |
| GET | /clientes/{id} | Busca cliente por ID |
| PUT | /clientes/{id} | Atualiza cliente (opcional) |
| DELETE | /clientes/{id} | Apaga cliente |
| POST | /produtos | Cria produto |
| GET | /produtos | Lista produtos |
| GET | /produtos/{id} | Busca produto por ID |
| PUT | /produtos/{id} | Atualiza produto (opcional) |
| DELETE | /produtos/{id} | Apaga produto |
| POST | /pedidos | Cria pedido (valida se o cliente e o produto existem) |
| GET | /pedidos | Lista pedidos |
| GET | /pedidos/{id} | Busca pedido por ID |
| PUT | /pedidos/{id} | Atualiza pedido (opcional) |
| DELETE | /pedidos/{id} | Apaga pedido |

## Como rodar

### Com MySQL (padrão)
1. Deixe o MySQL rodando na porta 3306.
2. Ajuste o usuário e a senha em `src/main/resources/application.properties`.
3. Rode a classe `BaoziStoreApplication` pela IDE, ou use `mvn spring-boot:run`.

O banco `baozi_store` e as tabelas são criados automaticamente.

### Com H2 (sem instalar nada)
```
mvn spring-boot:run -Dspring-boot.run.profiles=h2
```
Na IDE, coloque `h2` em *Active profiles* na configuração de execução.

A API sobe em `http://localhost:8080`.

## Testes no Postman
Importe `baozi-store.postman_collection.json` no Postman.

Ordem sugerida: criar Cliente → criar Produto → criar Pedido → listar tudo → buscar por ID → DELETE.

### Exemplos de JSON
```json
POST /clientes
{ "nome": "EduardoSEURU", "clienteDesde": "2026-11-27" }

POST /produtos
{ "nome": "Baozi Tradicional", "preco": 6.50, "estoque": true }

POST /pedidos
{ "clienteId": 1, "produtoId": 1, "quantidade": 5 }
```
