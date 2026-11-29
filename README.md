# PRATO — GeoPoint API
 
API REST desenvolvida em **Java com Spring Boot** para armazenar e disponibilizar a localização geográfica dos restaurantes do aplicativo **PRATO**.
 
Projeto da atividade avaliativa final de **Desenvolvimento Back-End** (Universidade Atitus).
 
## Links
 
| | |
|---|---|
| Repositório | https://github.com/gabrielmello1862/GeoPoint |
| API em produção (Render) | [COLE AQUI A URL DA API NO RENDER] |
 
## Sobre o projeto
 
O **PRATO** é um aplicativo de descoberta e reserva de mesas em restaurantes, com proposta semelhante à de aplicativos de delivery (como o iFood), mas voltado à reserva do espaço. Para o usuário encontrar restaurantes próximos, o aplicativo precisa saber onde cada um deles está.
 
A **GeoPoint API** é o back-end responsável por isso. Cada ponto cadastrado representa um restaurante:
 
| Campo | Tipo | Obrigatório | Regra | Uso no PRATO |
|---|---|---|---|---|
| `id` | UUID | gerado pela API | nunca é enviado pelo cliente | identificador do restaurante |
| `name` | texto | sim | não pode ser vazio nem só espaços | nome do restaurante |
| `description` | texto | não | — | informações complementares (culinária, endereço) |
| `latitude` | número | sim | entre -90 e 90 | posição no mapa |
| `longitude` | número | sim | entre -180 e 180 | posição no mapa |
 
## Tecnologias
 
- Java 17 ou superior
- Spring Boot 4.1
- JdbcTemplate (`spring-boot-starter-jdbc`) para as consultas SQL
- PostgreSQL
- Maven
- Docker (`Dockerfile` na raiz do projeto)
- Render (deploy do banco e da API)
- Postman (testes dos endpoints)
## Arquitetura
 
O projeto segue a arquitetura em camadas, com separação de responsabilidades:
 
```
src/main/java/br/edu/atitus/geopoint
├── controllers/    rotas HTTP (PointController, GeoPointController)
├── services/       regras de negócio e validações (PointService)
├── repositories/   acesso ao banco com JdbcTemplate (PointRepository)
├── dtos/           dados de entrada das requisições (PointRequest)
├── entities/       objeto persistido (PointEntity)
├── exceptions/     exceções personalizadas e tratamento global de erros
└── GeoPointApplication.java
 
src/main/resources
├── application.properties
└── schema.sql      criação da tabela points
```
 
Fluxo de uma requisição:
 
```
Cliente → Controller → Service → Repository → PostgreSQL
```
 
As dependências são injetadas pelo construtor (injeção de dependências do Spring).
 
## Endpoints
 
Recurso base: `/api/points`. Todos os dados trafegam em JSON.
 
| Operação | Método | Endpoint | Sucesso |
|---|---|---|---|
| Cadastrar | POST | `/api/points` | 201 Created |
| Listar todos | GET | `/api/points` | 200 OK |
| Consultar por ID | GET | `/api/points/{id}` | 200 OK |
| Alterar | PUT | `/api/points/{id}` | 200 OK |
| Excluir | DELETE | `/api/points/{id}` | 204 No Content |
 
### Regras de negócio
 
**Cadastro**
- `name`, `latitude` e `longitude` são obrigatórios.
- `name` não pode conter apenas espaços em branco.
- A latitude deve estar entre -90 e 90, e a longitude entre -180 e 180.
- Todos os campos de texto passam por `trim()`.
- Não é permitido cadastrar dois pontos com o mesmo nome.
**Alteração**
- O `id` vem pela URL (`@PathVariable`) e os dados pelo corpo da requisição (DTO).
- Se o ponto não existir, retorna 404 com mensagem informando que o ponto não foi localizado.
- Valem as mesmas validações e formatações do cadastro.
- A verificação de nome duplicado considera os demais registros e permite que o ponto mantenha o próprio nome.
**Exclusão**
- O `id` vem pela URL (`@PathVariable`).
- Se o ponto não existir, retorna 404 com mensagem informando que o ponto não foi localizado.
### Códigos de status
 
| Situação | Status |
|---|---|
| Cadastro realizado | 201 Created |
| Consulta realizada | 200 OK |
| Alteração realizada | 200 OK |
| Exclusão realizada | 204 No Content |
| Dados inválidos ou ausentes | 400 Bad Request |
| Nome duplicado | 400 Bad Request |
| Registro não encontrado | 404 Not Found |
| Erro interno inesperado | 500 Internal Server Error |
 
Em todos os erros, a API retorna uma mensagem clara informando o problema.
 
### Exemplos de requisição (cURL)
 
Os exemplos usam `http://localhost:8080`. Para a API em produção, troque pelo endereço do Render.
 
**Cadastrar**
```bash
curl --location 'http://localhost:8080/api/points' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Restaurante Sabor do Sul",
    "description": "Culinária gaúcha",
    "latitude": -28.2625000,
    "longitude": -52.4083000
}'
```
 
**Listar todos**
```bash
curl --location 'http://localhost:8080/api/points'
```
 
**Consultar por ID**
```bash
curl --location 'http://localhost:8080/api/points/{id}'
```
 
**Alterar**
```bash
curl --location --request PUT 'http://localhost:8080/api/points/{id}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Restaurante Sabor do Sul",
    "description": "Culinária gaúcha e massas",
    "latitude": -28.2625000,
    "longitude": -52.4083000
}'
```
 
**Excluir**
```bash
curl --location --request DELETE 'http://localhost:8080/api/points/{id}'
```
 
Troque `{id}` pelo UUID retornado no cadastro.
 
## Como rodar localmente
 
**Pré-requisitos:** Java 17 ou superior e PostgreSQL instalado.
 
1. Crie o banco de dados no PostgreSQL:
```sql
CREATE DATABASE geopoint;
```
2. Defina a senha do banco na variável de ambiente `DB_PASSWORD` (no IntelliJ: *Run → Edit Configurations → Environment variables*).
3. Execute a aplicação pela IDE (`GeoPointApplication`) ou pelo terminal:
```bash
./mvnw spring-boot:run
```
   No Windows: `mvnw.cmd spring-boot:run`.
4. A tabela `points` é criada automaticamente pelo `schema.sql` na inicialização.
5. A API fica disponível em `http://localhost:8080`.
 
### Variáveis de ambiente
 
| Variável | Descrição | Valor padrão |
|---|---|---|
| `PORT` | porta da aplicação | `8080` |
| `DB_URL` | URL JDBC do banco | `jdbc:postgresql://localhost:5432/geopoint` |
| `DB_USER` | usuário do banco | `postgres` |
| `DB_PASSWORD` | senha do banco | `postgres` |
 
A senha real do banco **não** fica no repositório: ela é informada por variável de ambiente.
 
## Deploy (Render)
 
O banco PostgreSQL e a API estão publicados no Render. No Web Service foram configuradas as variáveis `DB_URL`, `DB_USER` e `DB_PASSWORD`. A URL do banco segue o formato JDBC:
 
```
jdbc:postgresql://HOST:5432/NOME_DO_BANCO
```
 
Os endpoints foram testados no endereço de produção antes da entrega.
 
## Equipe
 
Integrantes em ordem alfabética:
 
| Nome completo | RA | E-mail institucional |
|---|---|---|
| Erick Gadini Mendonça | 1139777 | 1139777@atitus.edu.br |
| Estevan Miotto Bertosso | 1139560 | 1139560@atitus.edu.br |
| Gabriel Mello | 1139424 | 1139424@atitus.edu.br |
| João Rafael Dias Reus | 1139594 | 1139594@atitus.edu.br |
| João Victor Bordignon | 1137717 | 1137717@atitus.edu.br |
| Rodrigo Lordi Carneiro dos Santos | 1111500 | 1111500@atitus.edu.br |
 
## Contribuição individual
 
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
### Observação
 
Todo o desenvolvimento do projeto (código da API e versionamento no GitHub) foi realizado em um único computador, o do integrante Gabriel Mello. Por isso, os commits do repositório constam em nome de um único autor.
