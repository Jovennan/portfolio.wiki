Bem vindo a wiki do nosso APP Portifilio!

## RELACIONAMENTOS

### CONSTRUINDO UM NOVO APP

* Abra o terminal e digite o código abaixo, para criar um novo APP 

`$ rails new portfolio -d postgresql`

* Acesse a pasta do APP

`$ cd repositorio`

### Configurações do SGBD
* Edite o arquivo config/database.yml:
* Atualize as informações

```  
     username: seuUserDB
     password: senhaDoUserDB
     host: localhost
     port: 5432
```

* Salve

* No terminal digite:

`$ rails db:create`

### GERE OS PRIMEIROS MODELS

Gerando o Model Programmer

`$ rails g model Programmer name:string`

Gerando o Model Client

`$ rails g model Client name:string`

Gerando o Model Project

`$ rails g model Project description:string programmer:references client:references`

Migre as Tabelas

`$ rails db:migrate`

Relacione os Models

```
# app/models
