## Controllers e Views

### NOSSO 1º CONTROLLER

* Abra o terminal, na pasta do projeto portfolio

$ cd /caminho/do/projeto/portfolio

* Gere um Controller para o Model Programmer

$ rails generate controller Programmers index show new edit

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
```

AINDA NO ARQUIVO APP/CONTROLLERS/PROGRAMMERS_CONTROLLER.RB

* Adicione a action update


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