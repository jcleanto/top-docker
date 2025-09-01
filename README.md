## Descrição

Docker Compose para subir todos os microserviços e bancos de dados necessários.

## Instruções para clonar cada repositório

Crie um diretório em seu workspace local, por exemplo com o nome de ```desafio-tinnova``` e clone todos os repositórios dentro desse diretório.

Serviço de Gateway ([top-api-gateway](https://github.com/jcleanto/top-api-gateway)):
```bash
$ git clone git@github.com:jcleanto/top-api-gateway.git
```
Serviço de Backend ([top-finance](https://github.com/jcleanto/top-finance)):
```bash
$ git clone git@github.com:jcleanto/top-finance.git
```
Serviço de Backend ([top-users](https://github.com/jcleanto/top-users)):
```bash
$ git clone git@github.com:jcleanto/top-users.git
```
Serviço de Frontend ([frontend-principal](https://github.com/jcleanto/frontend-principal)):
```bash
$ git clone git@github.com:jcleanto/frontend-principal.git
```
Serviço de Frontend ([frontend-top-finance](https://github.com/jcleanto/frontend-top-finance)):
```bash
$ git clone git@github.com:jcleanto/frontend-top-finance.git
```
Serviço de Frontend ([frontend-top-users](https://github.com/jcleanto/frontend-top-users)):
```bash
$ git clone git@github.com:jcleanto/frontend-top-users.git
```

## Subir a aplicação por completo

```bash
$ docker-compose up --build
```

## Rodar as migrações e seed de dados

Para rodar as migrações e seeds de dados dos 2 serviços de backend (top-finance e top-users), espere primeiro o docker compose command subir toda as aplicações e só depois rode os comandos abaixo:

```bash
# Migrações
$ docker-compose exec top-finance npx knex migrate:latest
$ docker-compose exec top-users npx knex migrate:latest

# Seed de dados
$ docker-compose exec top-finance npx knex seed:run
$ docker-compose exec top-users npx knex seed:run
```
