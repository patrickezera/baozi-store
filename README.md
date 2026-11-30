# Baozi Store

API REST desenvolvida em Java com Spring Boot para gerenciamento de clientes, produtos e pedidos de uma loja fictícia.

O projeto foi desenvolvido como atividade acadêmica da disciplina de Desenvolvimento Web – Back-End, com o objetivo de aplicar conceitos de programação orientada a objetos, desenvolvimento de APIs REST e persistência de dados.

## Tecnologias utilizadas

- **Java 25** – Linguagem de programação.
- **Spring Boot 4.2.0** – Framework para desenvolvimento da aplicação.
- **Spring Web** – Criação e gerenciamento dos endpoints HTTP.
- **Spring Data JPA** – Persistência e acesso aos dados.
- **H2 Database** – Banco de dados utilizado no projeto.
- **Maven** – Gerenciamento de dependências e construção da aplicação.
- **Postman** – Testes das requisições HTTP.

## Funcionalidades

A API disponibiliza operações CRUD básicas para três entidades:

- **Clientes:** cadastro, listagem, consulta por ID e exclusão.
- **Produtos:** cadastro, listagem, consulta por ID e exclusão.
- **Pedidos:** cadastro, listagem, consulta por ID e exclusão.

## Estrutura do projeto

O código está organizado em pacotes, separando as responsabilidades da aplicação:

```text
baozi-store/
├── src/
│   ├── main/
│   │   ├── java/br/com/baozistore/
│   │   │   ├── controller/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   └── BaoziStoreApplication.java
│   │   └── resources/
│   └── test/
├── data/
├── .gitignore
├── pom.xml
└── README.md
```

### Organização dos pacotes

| Pacote | Responsabilidade |
|---|---|
| `model` | Contém as entidades Cliente, Produto e Pedido. |
| `repository` | Contém as interfaces de acesso e persistência dos dados. |
| `controller` | Contém os endpoints responsáveis por receber e processar as requisições HTTP. |

## Endpoints disponíveis

A aplicação utiliza o endereço base `http://localhost:8080`.

### Clientes

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/clientes` | Cadastrar cliente |
| GET | `/clientes` | Listar clientes |
| GET | `/clientes/{id}` | Consultar cliente por ID |
| DELETE | `/clientes/{id}` | Excluir cliente |

### Produtos

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/produtos` | Cadastrar produto |
| GET | `/produtos` | Listar produtos |
| GET | `/produtos/{id}` | Consultar produto por ID |
| DELETE | `/produtos/{id}` | Excluir produto |

### Pedidos

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/pedidos` | Cadastrar pedido |
| GET | `/pedidos` | Listar pedidos |
| GET | `/pedidos/{id}` | Consultar pedido por ID |
| DELETE | `/pedidos/{id}` | Excluir pedido |

## Exemplos de requisições

As requisições POST recebem dados no formato JSON.

**Cadastrar cliente – POST `/clientes`**

```json
{
  "nome": "Nome do Cliente",
  "clienteDesde": "2026-11-29"
}
```

**Cadastrar produto – POST `/produtos`**

```json
{
  "nome": "Baozi Tradicional",
  "preco": 12.90,
  "estoque": true
}
```

**Cadastrar pedido – POST `/pedidos`**

```json
{
  "clienteId": 65,
  "produtoId": 33,
  "quantidade": 3
}
```

**Observação:** Antes de cadastrar um pedido, é necessário que os registros do cliente e do produto já estejam cadastrados no sistema. Os valores informados nos campos `clienteId` e `produtoId` devem corresponder aos identificadores existentes no banco de dados. Portanto, os IDs utilizados no exemplo são ilustrativos e podem variar conforme os registros cadastrados.

## Como executar o projeto

**Pré-requisitos:**
- Java JDK 26 ou compatível com a configuração do projeto.
- Maven (opcional, pois o projeto possui Maven Wrapper).

**Execução pelo terminal:**

1. Clone o repositório:

```bash
git clone https://github.com/patrickezera/baozi-store.git
```

2. Acesse a pasta do projeto:

```bash
cd baozi-store
```

3. Execute a aplicação no Windows:

```bash
mvnw.cmd spring-boot:run
```

No Linux ou macOS:

```bash
./mvnw spring-boot:run
```

Após a inicialização, a API estará disponível em:

`http://localhost:8080`

## Banco de dados

O projeto utiliza o H2 Database com armazenamento em arquivo, configurado para persistir os dados localmente.

URL de conexão:

`jdbc:h2:file:./data/exemplo`

## Testes

Os endpoints foram testados utilizando o Postman, contemplando as operações de cadastro, listagem, consulta por identificador e exclusão para as três entidades.

## Autor

**Patrick Iury Zanatta**

Projeto acadêmico – Desenvolvimento Web / Back-End.

## Repositório

[github.com/patrickezera/baozi-store](https://github.com/patrickezera/baozi-store)
