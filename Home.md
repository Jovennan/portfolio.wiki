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
# app/models/programmer.rb
class Programmer < AplicationRecord
  has_many :projects
  has_many :clients, through: :projects
end

# app/model/client.rb
class Client < Aplication
  has_many :projects
  has_many :programmers, through: :projects
end

# app/model/project.rb
class Project < ActiveRecord::Base
  belongs_to :programmer
  belongs_to :client
end
```

Acesse o console:

```
$ rails console
$ programmer = Programmer.create(name: 'Juquinha')
$ client = Client.create(name: 'Armazém Paraíba')
$ programmer.projects.create(client: client, description: 'Chega Já - Sistema de entregas')
```

### GERE OS DEMAIS MODELS

Gerando o Model Schedule

`$ rails g model Schedule initial_date:date final_date:date project:references`

Gerando o Model Task

`$ rails g model Task description:string schedule:references`