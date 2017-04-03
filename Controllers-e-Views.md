NOSSO 1º CONTROLLER

* Abra o terminal, na pasta do projeto portfolio

```
$ cd /caminho/do/projeto/portfolio
```

* Gere um Controller para o Model Programmer

```
$ rails generate controller Programmers index show new edit
```

EDITE O ARQUIVO APP/CONTROLLERS/PROGRAMMERS_CONTROLLER.RB

*Edite as actions geradas

```
 before_action :set_programmer, only: [:show, :edit, :update, :destroy]

  def index
    @programmers = Programmer.all
  end

  def show
    @programmer = Programmer.find(params[:id])
  end

  def new
    @programmer = Programmer.new
  end

  def edit
    @programmer = Programmer.find(params[:id])
  end
```

AINDA NO ARQUIVO APP/CONTROLLERS/PROGRAMMERS_CONTROLLER.RB

*Adicione a action create

```
def create
    @programmer = Programmer.new(programmer_params)
    respond_to do |format|
      if @programmer.save
        format.html { redirect_to @programmer,
          notice: 'Programador cadastrado com sucesso.' }
        format.json { render :show, status: :created,
          location: @programmer }
      else
        format.html { render :new }
        format.json { render json: @programmer.errors,
          status: :unprocessable_entity }
      end
    end
  end
```

AINDA NO ARQUIVO APP/CONTROLLERS/PROGRAMMERS_CONTROLLER.RB

* Adicione a action update

```
def update
    respond_to do |format|
      if @programmer.update(programmer_params)
        format.html { redirect_to @programmer.
          notice: 'Programador atualizado com sucesso.' }
        format.json { render :show, status: :ok, 
          location: @programmer }
      else
        format.html { render :edit }
        format.json { render json: @programmer.errors,
          status: :unprocessable_entity }
      end
   end
  end
```

AINDA NO ARQUIVO APP/CONTROLLERS/PROGRAMMERS_CONTROLLER.RB

* Adicione a action destroy

```
def destroy
    @programmer.destroy
    respond_to do |format|
      format.html { redirect_to programmers_url,
        notice: 'Programador removido com sucesso.' }
      format.json { head :no_content}
  end
end
```

AINDA NO ARQUIVO APP/CONTROLLERS/PROGRAMMERS_CONTROLLER.RB

* Adicione as actions privadas set_programmer e programmer_params

```
private
  def set_programmer
    @programmer = Programmer.find(params[:id])
  end

  def programmer_params
    params.require(:programmer).permit(:name)
  end
```

NOSSA VIEW PARA A LISTA DE PROGRAMADORES

* Edite o arquivo app/views/programmers/index.html.erb

```
<p id="notice"><%= notice %></p>

<h1>Programadores</h1>

<table class="table table table-hover">
 <thead>
    <tr>
      <th>ID</th>
      <th>Nome</th>
      <th colspan="3"></th>
    </tr>
 </thead>

<tbody>
    <% @programmers.each do |programmer| %>
      <tr>
        <td><%= programmer.id %></td>
        <td><%= programmer.name %></td>
        <td><%= link_to 'Mostrar', programmer_path(programmer),
        class: 'btn btn-primary' %></td>
        <td><%= link_to 'Editar', edit_programmer_path(programmer),
        class: 'btn btn-warning' %></td>
        <td><%= link_to 'Excluir', programmer_path(programmer),
        class: 'btn btn-danger', method: :delete, data: { confirm: 'Você conforma a exclusão?'} %></td>
      </tr>
    <% end %>
  </tbody>
</table>

<br>

<%= link_to 'Novo Programador', new_programmer_path, class: 'btn btn-primary' %>
```

CRIE UM PARTIAL PARA O FORM DE PROGRAMADORES

* No diretório app/views/programmers/

* crie o arquivo _form.html.erb

```
<div class="row">
  <div class="col-md-6 col-md-offset-3 col-xs-12">
    <%= form_for(programmer) do |f| %>
      <% if programmer.errors.any? %>
        <div id="error_explanation">
          <h2><%= pluralize(programmer.errors.count, "error") %>
            prohibited this programmer from being saved:
           </h2>
           <ul>
              <% programmer.erros.full_messages.each do |message| %>
                <li><%= message %>></li>
           <% end %>
           </ul>
         </div>
       <% end %>
      <div class="form-group">
        <%= f.label :name %>
        <%= f.text_field :name, class: 'form-control' %>
      </div>

      <div class="actions">
        <%= f.submit %>
      </div>
     <% end %>
  </div>
</div>
```

NOSSA VIEW PARA CADASTRAR UM PROGRAMADOR

* Edite o arquivo app/views/programmers/new.html.erb

```
<h1>Novo Programador</h1>

  <%= render 'form', programmer: @programmer %>

  <%= link_to 'Voltar', programmers_path %>
```

NOSSA VIEW PARA EDITAR UM PROGRAMADOR

* Edite o arquivo app/views/programmers/edit.html.erb

```
<%= render 'form', programmer: @programmer %>

<%= link_to 'Mostrar', @programmer, class: 'btn btn-primary' %>
<%= link_to 'Voltar', programmers_path, class: 'btn btn-default' %>
```

NOSSA VIEW PARA EXIBIR UM PROGRAMADOR

* Edite o arquivo app/views/programmers/show.html.erb

```
<p id="notice"><%= notice %></p>

<p>
  <strong>Programador:</strong>
  <%= @programmer.name %>
</p>

<p>
  <strong>ID<</strong>
  <%= @programmer.id %>
</p>

<%= link_to 'Editar', edit_programmer_path(@programmer),
class: 'btn btn-warning' %>
<%= link_to 'Voltar', programmers_path %>
```

EDITANDO O TAMPLATE DO LAYOUT

* Edite o arquivo app/views/layout/application.html.erb

```
<div class="navbar navbar-default navbar-fixed-top">
  <div class="navbar-inner">
    <div class="container">
       <ul class="nav navbar-nav">
          <li><a href="/">Início</a></li>
          <li><a href="/programmers">Programadores</a></li>
       </ul>
     </div>
   </div>
 </div>
<div class="corpo container">
  <%= yield %>
</div>

<footer>
 <div class="container">
  UNIPE 2017
 </div>
</footer>
```

ATUALIZANDO NOSSAS ROTAS

* Edite o arquivo config/routes.rb

```
resources: programmers
```