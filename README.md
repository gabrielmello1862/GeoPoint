<h1 align="center">PRATO — GeoPoint API</h1>

<p align="center">
  Atividade Avaliativa Final — Desenvolvimento Back-End · Universidade Atitus<br>
  Professor: Luciano Rodrigo Ferretto · Entrega: 29/11/2026
</p>

| | |
|---|---|
| Repositório (público) | https://github.com/gabrielmello1862/GeoPoint |
| API em produção (Render) | [https://URL-DA-API.onrender.com](https://dashboard.render.com/d/dpg-dc2comnlk1mc739ike6g-a) |

---

## 4.1. Nome do aplicativo

**PRATO**

A API de geolocalização que sustenta o aplicativo chama-se **GeoPoint**.

## 4.2. Logo do aplicativo

<img width="700" height="700" alt="logo" src="https://github.com/user-attachments/assets/ddd67d0d-187a-4fa2-9196-b6d72c6911cc" />


## 4.3. Integrantes do grupo

Integrantes em ordem alfabética:

| Nome completo | RA | E-mail institucional |
|---|---|---|
| Erick Gadini Mendonça | 1139777 | 1139777@atitus.edu.br |
| Estevan Miotto Bertosso | 1139560 | 1139560@atitus.edu.br |
| Gabriel Mello | 1139424 | 1139424@atitus.edu.br |
| João Rafael Dias Reus | 1139594 | 1139594@atitus.edu.br |
| João Victor Bordignon | 1137717 | 1137717@atitus.edu.br |
| Rodrigo Lordi Carneiro dos Santos | 1111500 | 1111500@atitus.edu.br |

## 4.4. Explicação do tema do aplicativo

O PRATO é um aplicativo de descoberta e reserva de mesas em restaurantes, com proposta semelhante à de aplicativos de delivery como o iFood, mas voltado à reserva do espaço. Para que o usuário encontre restaurantes próximos, o aplicativo precisa saber onde cada um deles está.

A **GeoPoint API**, desenvolvida neste projeto, é o back-end responsável por armazenar e disponibilizar essa **geolocalização**. Cada ponto cadastrado representa um restaurante:

| Campo | Tipo | Obrigatório | Uso no PRATO |
|---|---|---|---|
| `id` | UUID | gerado pela API | identificador único do restaurante |
| `name` | texto (até 100 caracteres) | sim | nome do restaurante |
| `description` | texto (até 255 caracteres) | não | informações complementares (culinária, endereço) |
| `latitude` | número (-90 a 90) | sim | posição do restaurante no mapa |
| `longitude` | número (-180 a 180) | sim | posição do restaurante no mapa |

O escopo desta entrega é exclusivamente a geolocalização: o CRUD da entidade **Point**, sem entidades ou endpoints adicionais para o tema. As demais telas do aplicativo (login, cadastro, home, restaurante, pedidos, mapa, filtros e assinatura Premium) foram prototipadas no Figma e não fazem parte deste back-end.

## 4.5. Descrição técnica do back-end

### 4.5.1. Arquitetura e tecnologias

O back-end foi desenvolvido em **Java** com **Spring Boot**, seguindo a arquitetura em camadas, com separação entre **Controller**, **Service** e **Repository**. As dependências são fornecidas pela **injeção de dependências** do Spring, via construtor. Os dados são persistidos em **PostgreSQL** e as consultas SQL são executadas com **JdbcTemplate**.

- Java e Spring Boot (Spring Web e Spring JDBC)
- PostgreSQL como banco de dados, com a tabela criada pelo script `schema.sql`
- JdbcTemplate para as consultas SQL
- DTO para receber os dados das requisições e entidade para representar o objeto persistido
- Tratamento de exceções com respostas HTTP coerentes
- Maven para gerenciar o projeto e Docker para empacotar a aplicação
- Render para publicar o banco de dados e a API na nuvem
- Postman para testar os endpoints

### 4.5.2. Organização do código

Fluxo de uma requisição:

```
Cliente > Controller > Service > Repository > PostgreSQL
```

```
src/main/java/br/edu/atitus/geopoint
├── controllers/    PointController, GeoPointController
├── services/       PointService
├── repositories/   PointRepository
├── dtos/           PointRequest
├── entities/       PointEntity
├── exceptions/     exceções personalizadas e tratamento global de erros
└── GeoPointApplication.java

src/main/resources
├── application.properties
└── schema.sql
```

| Camada (pacote) | Classes | Responsabilidade |
|---|---|---|
| `controllers` | `PointController`, `GeoPointController` | Recebem as requisições HTTP, chamam o Service e devolvem a resposta com o status correto. |
| `services` | `PointService` | Regras de negócio: validações, `trim()` nos textos, verificação de nome duplicado e de existência do ponto. |
| `repositories` | `PointRepository` | Acesso ao banco com JdbcTemplate: inserir, listar, buscar por id, alterar, excluir e verificar nome existente. |
| `dtos` | `PointRequest` | Dados de entrada das requisições de cadastro e alteração (sem o `id`, que é gerado pela API). |
| `entities` | `PointEntity` | Representa o ponto geográfico (restaurante) com id, name, description, latitude e longitude. |
| `exceptions` | exceções personalizadas e tratamento global | Transformam os erros previsíveis em respostas HTTP 400 (dados inválidos) e 404 (não encontrado). |

### 4.5.3. Banco de dados

Tabela `points`: `id` (UUID, chave primária), `name` (até 100 caracteres, obrigatório), `description` (até 255 caracteres), `latitude` e `longitude` (numéricos, obrigatórios). A tabela é criada automaticamente na inicialização da aplicação pelo `schema.sql`.

A conexão é configurada por variáveis de ambiente, de modo que a senha não fica no código:

| Variável | Descrição | Valor padrão (uso local) |
|---|---|---|
| `PORT` | porta da aplicação | `8080` |
| `DB_URL` | URL JDBC do banco | `jdbc:postgresql://localhost:5432/geopoint` |
| `DB_USER` | usuário do banco | `postgres` |
| `DB_PASSWORD` | senha do banco | `postgres` |

### 4.5.4. Regras de negócio e validações

**Cadastro**
- `name`, `latitude` e `longitude` são obrigatórios.
- `name` não pode conter apenas espaços em branco.
- A latitude deve estar entre -90 e 90, e a longitude entre -180 e 180.
- Todos os campos de texto passam por `trim()`.
- Não é permitido cadastrar dois pontos com o mesmo nome.

**Alteração**
- O `id` vem pela URL (`@PathVariable`) e os novos dados pelo corpo da requisição, por meio de um DTO.
- Antes de alterar, o sistema verifica se o ponto existe. Se não existir, retorna 404 com mensagem informando que o ponto não foi localizado.
- Valem as mesmas validações e formatações do cadastro.
- A verificação de nome duplicado considera os demais registros e permite que o ponto mantenha o próprio nome.

**Exclusão**
- O `id` vem pela URL (`@PathVariable`).
- Antes de excluir, o sistema verifica se o ponto existe. Se não existir, retorna 404 com mensagem informando que o ponto não foi localizado.

### 4.5.5. Códigos de status HTTP

| Situação | Status HTTP |
|---|---|
| Cadastro realizado com sucesso | 201 – Created |
| Consulta realizada com sucesso | 200 – OK |
| Alteração realizada com sucesso | 200 – OK |
| Exclusão realizada com sucesso | 204 – No Content |
| Dados inválidos ou ausentes | 400 – Bad Request |
| Tentativa de cadastro com nome duplicado | 400 – Bad Request |
| Registro não encontrado | 404 – Not Found |
| Erro interno inesperado | 500 – Internal Server Error |

Em todos os erros, a API retorna uma mensagem clara informando o problema ocorrido.

### 4.5.6. Documentação dos endpoints

Os exemplos usam o endereço da API em produção (seção 4.8). Nos exemplos que usam o id `a959cdc3-947a-4d85-aa4d-73440800f47a`, troque esse valor pelo id retornado no cadastro.

#### 1) `POST /api/points` — Cadastrar ponto

Cadastra um novo ponto geográfico (restaurante). O `id` é gerado pela API.
Respostas: **201** com o ponto cadastrado; **400** para dados inválidos, ausentes ou nome duplicado.

```bash
curl --location 'https://URL-DA-API.onrender.com/api/points' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Restaurante Sabor do Sul",
    "description": "Culinária gaúcha",
    "latitude": -28.2625000,
    "longitude": -52.4083000
}'
```

Exemplo de resposta (201):

```json
{
    "id": "a959cdc3-947a-4d85-aa4d-73440800f47a",
    "name": "Restaurante Sabor do Sul",
    "description": "Culinária gaúcha",
    "latitude": -28.2625000,
    "longitude": -52.4083000
}
```

#### 2) `GET /api/points` — Listar todos os pontos

Retorna todos os pontos cadastrados.
Resposta: **200** com a lista (lista vazia quando não há registros).

```bash
curl --location 'https://URL-DA-API.onrender.com/api/points'
```

#### 3) `GET /api/points/{id}` — Consultar ponto por ID

Retorna um ponto específico pelo UUID.
Respostas: **200** com o ponto; **404** se não for localizado.

```bash
curl --location 'https://URL-DA-API.onrender.com/api/points/a959cdc3-947a-4d85-aa4d-73440800f47a'
```

#### 4) `PUT /api/points/{id}` — Alterar ponto

Altera os dados de um ponto existente.
Respostas: **200** com o ponto alterado; **400** para dados inválidos ou nome já usado por outro ponto; **404** se o ponto não existir.

```bash
curl --location --request PUT 'https://URL-DA-API.onrender.com/api/points/a959cdc3-947a-4d85-aa4d-73440800f47a' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Restaurante Sabor do Sul",
    "description": "Culinária gaúcha e massas",
    "latitude": -28.2625000,
    "longitude": -52.4083000
}'
```

#### 5) `DELETE /api/points/{id}` — Excluir ponto

Exclui um ponto pelo UUID.
Respostas: **204** sem corpo; **404** se o ponto não for localizado.

```bash
curl --location --request DELETE 'https://URL-DA-API.onrender.com/api/points/a959cdc3-947a-4d85-aa4d-73440800f47a'
```

#### 6) `GET /helloworld` — Rota de teste

Rota simples da classe `GeoPointController`, usada para verificar se a aplicação está no ar. Recebe o parâmetro opcional `name` (padrão: `world`) e retorna um texto de saudação.
Resposta: **200**.

```bash
curl --location 'https://URL-DA-API.onrender.com/helloworld?name=PRATO'
```

Resposta: `Hello, PRATO!`

### 4.5.7. Como rodar localmente

**Pré-requisitos:** Java 17 ou superior e PostgreSQL instalado.

1. Crie o banco de dados:
   ```sql
   CREATE DATABASE geopoint;
   ```
2. Informe a senha do banco na variável de ambiente `DB_PASSWORD` (no IntelliJ: *Run → Edit Configurations → Environment variables*).
3. Execute a classe `GeoPointApplication` pela IDE ou pelo terminal:
   ```bash
   ./mvnw spring-boot:run
   ```
   No Windows: `mvnw.cmd spring-boot:run`.
4. A tabela `points` é criada automaticamente. A API fica disponível em `http://localhost:8080`.

## 4.6. Descrição da contribuição individual

### Erick Gadini Mendonça
RA: 1139777 | E-mail: 1139777@atitus.edu.br
- **Design:** prototipou no Figma as telas de filtros.
- **Testes:** testou os endpoints da API no Postman.

### Estevan Miotto Bertosso
RA: 1139560 | E-mail: 1139560@atitus.edu.br
- **Design:** prototipou no Figma a tela inicial (home), a tela do restaurante, a tela de perfil, a tela de confirmação e todo o fluxo das telas de assinatura do Premium, referentes ao aplicativo PRATO.
- **Publicação:** realizou o deploy da API na nuvem (Render), deixando-a acessível publicamente.

### Gabriel Mello
RA: 1139424 | E-mail: 1139424@atitus.edu.br
- **Design:** prototipou no Figma as telas de login e cadastro.
- **Back-end:** implementou a camada de persistência (`PointRepository`) com JdbcTemplate e o script `schema.sql`, e versionou o código no GitHub.

### João Rafael Dias Reus
RA: 1139594 | E-mail: 1139594@atitus.edu.br
- **Design:** prototipou no Figma a tela da página do restaurante, a tela de recuperação de senha (esqueci a senha) e a tela de termos de uso.

### João Victor Bordignon
RA: 1137717 | E-mail: 1137717@atitus.edu.br
- **Back-end:** implementou o pacote `exceptions`, com as exceções personalizadas e o tratamento global de erros (status HTTP 400 e 404).
- **Documentação:** elaborou o relatório do projeto.

### Rodrigo Lordi Carneiro dos Santos
RA: 1111500 | E-mail: 1111500@atitus.edu.br
- **Design:** prototipou no Figma a tela de finalização do pedido (resumo do pedido, valores, cupom, forma de pagamento Pix/crédito/débito, CPF na nota e endereço do restaurante) e a tela de mapa.
- **Interações:** criou o carrossel interativo da seção "Mais pedidos", com variantes de componente, troca por arraste e Smart Animate, e indicadores de página que acompanham o produto exibido. Também criou os estados do botão "Escolher Restaurante" (default, hover e pressed) e configurou a navegação entre as telas do fluxo de pedido.

**Observação:** todo o desenvolvimento do projeto (código da API e versionamento no GitHub) foi realizado em um único computador, o do integrante Gabriel Mello. Por isso, os commits do repositório constam em nome de um único autor.

## 4.7. Link do repositório do back-end

https://github.com/gabrielmello1862/GeoPoint

O repositório é público.

## 4.8. Link da API em produção (nuvem)

https://URL-DA-API.onrender.com

A API está publicada no Render e foi testada no endereço de produção com todos os endpoints. Por ser uma hospedagem gratuita, o primeiro acesso após um período sem uso pode demorar alguns instantes.
