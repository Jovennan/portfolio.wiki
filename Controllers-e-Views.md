Aula 5 - Controllers e Views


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


Por hoje é isso...