# User

Serviço de usuários do [agendador de tarefas](https://github.com/Neyzim/bff-scheduler). Cuida de cadastro, login com JWT, endereços e telefones, e consulta CEP na API do ViaCEP.

## Endpoints

| Método | Rota | Descrição | Exige token |
|---|---|---|---|
| POST | `/user` | Cadastra um usuário | Não |
| POST | `/user/login` | Faz login e devolve o token | Não |
| GET | `/user?email=` | Busca um usuário pelo e-mail | Sim |
| PUT | `/user` | Atualiza os dados do usuário | Sim |
| DELETE | `/user/delete/{email}` | Remove um usuário | Sim |
| POST / PUT | `/user/address` | Cadastra ou atualiza um endereço | Sim |
| POST / PUT | `/user/phone` | Cadastra ou atualiza um telefone | Sim |
| GET | `/user/address/{cep}` | Consulta um CEP | Não |

## Tecnologias

Java 21, Spring Boot 4, Spring Security, JWT, Spring Data JPA, PostgreSQL, OpenFeign, Swagger/OpenAPI e Docker.

## Como rodar

Requisitos: Docker e JDK 21.

```bash
docker compose up -d db
./gradlew bootRun
```

A API sobe em http://localhost:8080, com documentação em http://localhost:8080/swagger-ui.html.

Para rodar o sistema completo, veja o [bff-scheduler](https://github.com/Neyzim/bff-scheduler).
