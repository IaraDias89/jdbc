# JDBC — Condomínio

Projeto em **Java com Spring Boot** que usa **Spring JDBC (`JdbcTemplate`)** para acessar um banco de dados relacional. O cenário é um **sistema de condomínio**, com proprietários e apartamentos.

Esta é a etapa inicial do projeto: a aplicação sobe, conecta no banco **H2** em memória e **cria as tabelas** pelo código.

**Autora:** Iara Dias
**Curso:** Tecnologia em Sistemas para Internet — IFTM, Campus Uberlândia Centro

---

## Tecnologias

| Item | Uso |
|---|---|
| Java 21 | Linguagem |
| Spring Boot 4.1.1 | Base da aplicação |
| Spring JDBC (`JdbcTemplate`) | Execução de comandos SQL pelo código |
| H2 Database | Banco de dados em memória |
| H2 Console | Tela web para consultar o banco |
| Spring Web MVC e Thymeleaf | Parte web da aplicação |
| Lombok | Menos código repetido nas classes |
| Maven (wrapper) | Gerenciamento e execução do projeto |

## O que o projeto faz

Ao iniciar, a classe `CondominioApplication` implementa `CommandLineRunner` e, no método `run`, usa o `JdbcTemplate` para criar duas tabelas:

```sql
CREATE TABLE proprietario (
  id_proprietario SERIAL,
  nome            VARCHAR(45),
  telefone        VARCHAR(45)
);

CREATE TABLE apartamento (
  id_apartamento               SERIAL,
  qtde_quartos                 INT,
  nro_porta                    INT,
  tipo                         VARCHAR(45),
  proprietario_id_proprietario INT
);
```

### Modelo de dados

| Tabela | Colunas | Descrição |
|---|---|---|
| `proprietario` | `id_proprietario`, `nome`, `telefone` | Dono de um ou mais apartamentos |
| `apartamento` | `id_apartamento`, `qtde_quartos`, `nro_porta`, `tipo`, `proprietario_id_proprietario` | Unidade do condomínio, ligada ao proprietário pela última coluna |

Relacionamento: **um proprietário pode ter vários apartamentos** (1:N).

## Configuração do banco

Definida em `src/main/resources/application.properties`:

| Propriedade | Valor |
|---|---|
| `spring.datasource.url` | `jdbc:h2:mem:testdb` |
| `spring.h2.console.enabled` | `true` |
| `spring.h2.console.path` | `/h2-console` |

> O banco é **em memória**: os dados e as tabelas são recriados a cada vez que a aplicação inicia e desaparecem quando ela é encerrada.

## Como executar

**Pré-requisito:** Java 21 instalado.

```bash
# Linux ou macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

Também é possível abrir a pasta no **IntelliJ**, **VS Code** ou **Eclipse** e executar a classe `CondominioApplication`.

### Acessando

| Endereço | O que abre |
|---|---|
| http://localhost:8080/ | Página inicial "Meu Condomínio" |
| http://localhost:8080/h2-console | Console do banco H2 |

No console do H2, use:
- **JDBC URL:** `jdbc:h2:mem:testdb`
- **User Name:** `sa`
- **Password:** deixe em branco

Depois de conectar, rode `SELECT * FROM proprietario;` e `SELECT * FROM apartamento;` para ver as tabelas criadas.

## Estrutura do projeto

```text
jdbc/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/condominio/condominio/
    │   │   └── CondominioApplication.java
    │   └── resources/
    │       ├── application.properties
    │       └── static/index.html
    └── test/java/condominio/condominio/
        └── CondominioApplicationTests.java
```

| Arquivo | Função |
|---|---|
| `CondominioApplication.java` | Inicia o Spring Boot e cria as tabelas com `JdbcTemplate` |
| `application.properties` | Configura o banco H2 e o console |
| `static/index.html` | Página inicial do sistema |
| `CondominioApplicationTests.java` | Teste que verifica se a aplicação inicia |

## Conceitos aplicados

- Acesso a banco de dados com **JDBC** pelo `JdbcTemplate` do Spring
- Injeção de dependência com `@Autowired`
- Execução de código ao iniciar a aplicação com `CommandLineRunner`
- Criação de tabelas com comandos **DDL** (`CREATE TABLE`)
- Banco **H2** em memória e uso do console web

## Próximos passos

- Declarar chaves primárias (`PRIMARY KEY`) e a chave estrangeira entre `apartamento` e `proprietario`
- Inserir dados de exemplo
- Implementar as operações de cadastro, consulta, alteração e exclusão (CRUD)
- Mostrar os dados na página web
