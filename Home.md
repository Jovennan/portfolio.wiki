Bem vindo a wiki do nosso APP Portfolio!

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
class Client < ApplicationRecord
  has_many :projects
  has_many :programmers, through: :projects
end

# app/model/project.rb
class Project < ApplicationRecord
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

Migre as Tabelas

`$ rails db:migrate`

### RELACIONE OS MODELS

```
# app/model/project.rb
class Project < ApplicationRecord
  belongs_to :programmer
  belongs_to :client

  has_one :schedule
end

# app/model/schedule.rb
class Schedule < ApplicationRecord
  belongs_to :project
  has_many :tasks
end

# app/model/task.rb
class Task < ApplicationRecord
  belongs_to :schedule
end
```

### ACESSE O CONSOLE

```
$ rails console
irb(main):001:0> ENV["TZ"] = "America/Recife"
irb(main):001:0> initial = Date.parse("2 Apr 2017")
irb(main):001:0> final = Date.parse("2 Jul 2017")
irb(main):001:0> schedule = Schedule.create(initial_date: initial, final_date: final, project: Project.find_by(id: 1))
```

### CONTINUANDO O CONSOLE

```
irb(main):001:0> task1 = Task.create(description: 'Levantamento de Requisitos', schedule: schedule)
irb(main):001:0> task2 = Task.create(description: 'Definindo a Arquitetura', schedule: schedule)
irb(main):001:0> task3 = Task.create(description: 'Modelagem do Banco de Dados', schedule: schedule)
```

### AINDA NO CONSOLE

```
irb(main):001:0> task1.schedule
irb(main):001:0> task1.schedule.project
irb(main):001:0> task1.schedule.project.client.name
irb(main):001:0> task1.schedule.project.programmer.name
```
Mude para o console do Banco de Dados

`$ rails db`

```
postgres=# SELECT * FROM projects;               
postgres=# SELECT * FROM tasks;
postgres=# SELECT * FROM schedules;
postgres=# SELECT * FROM programmers;             
postgres=# SELECT * FROM clients;	                
postgres=# SELECT Tasks.id, Schedules.initial_date, Tasks.description FROM Tasks INNER JOIN Schedules ON Tasks.schedule_id=Schedules.id;
```

### VERSIONANDO NOSSO APP
Acesso a pasta do APP

```
$ git init
$ git add -A
$ git commit -m "Camada Model concluida"
```

### NO NAVEGADOR
* Acesse sua conta do github

### No terminal

```
$ git remote add origin git@github.com:seuUsuario/portifolio.git
$ git push -u origin master
```

Nosso 1º Controller

Abra o terminal, na pasta do projeto portfolio

$ cd /caminho/do/projeto/portfolio
Gere um Controller para o Model Programmer

$ rails generate controller Programmers index show new edit
Edite o arquivo app/controllers/programmers_controller.rb

Edite as actions geradas


Ainda no arquivo app/controllers/programmers_controller.rb

Adicione a action create


Ainda no arquivo app/controllers/programmers_controller.rb

Adicione a action update


Ainda no arquivo app/controllers/programmers_controller.rb

Adicione a action destroy


Ainda no arquivo app/controllers/programmers_controller.rb

Adicione as actions privadas set_programmer e programmer_params


Nossa View para a lista de Programadores

Edite o arquivo app/views/programmers/index.html.erb




Crie um partial para o form de Programadores

no diretório app/views/programmers/

crie o arquivo _form.html.erb



Nossa View para cadastrar um Programador

Edite o arquivo app/views/programmers/new.html.erb


Nossa View para editar um Programador

Edite o arquivo app/views/programmers/edit.html.erb


Nossa View para exibir um Programador

Edite o arquivo app/views/programmers/show.html.erb


Editando o Tamplate do Layout

Edite o arquivo app/views/layout/application.html.erb


atualizando nossas Rotas

Edite o arquivo config/routes.rb