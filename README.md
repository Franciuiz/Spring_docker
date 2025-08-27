# Spring_docker

Um simples CRUD com postgres via docker

## Libs usadas:

- Spring Boot DevTools
- Spring Web
- Spring Data JPA
- Docker Compose Support
- PostgreSQL Driver
- Open API/Swagger

### Endpoints via Swagger

`localhost:8080/routes.html` acessa por padrão os endpoints via Swagger, para modificar isso, basta alterar o arquivo `application.properties`
na linha `springdoc.swagger-ui.path`.




GET: `localhost:8080/funcionario`

GET by Id: `localhost:8080/funcionario/{id}`

POST: `localhost:8080/funcionario`

`{
"nome": "xxxx",
"dataNascimento": "dd/mm/yyyy",
"salario": "0.99",
"funcao": "xxxxx"
}`

PUT: `localhost:8080/funcionario/{id}`

`{
"nome": "xxxx",
"dataNascimento": "dd/mm/yyyy",
"salario": "0.99",
"funcao": "xxxxx"
}`

DELETE: `localhost:8080/funcionario/{id}`