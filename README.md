# To-Do List

Aplicação Django de lista de tarefas com tags, criada como projeto prático de estudo.

Ela permite cadastrar tarefas com data de criação automática, um prazo opcional, marcar como concluídas/pendentes e organizá-las por tags.

## Funcionalidades

- CRUD completo de **tarefas**
  - conteúdo da tarefa
  - data e hora de criação (gerada automaticamente)
  - prazo opcional (data e hora)
  - status: concluída / não concluída
  - associação com uma ou mais **tags**
- CRUD completo de **tags**
- Botão para **Concluir / Desfazer** uma tarefa diretamente na lista
- Ordenação das tarefas:
  - primeiro as **não concluídas**
  - depois as concluídas
  - dentro de cada grupo, da **mais recente para a mais antiga**
- Layout minimalista:
  - sidebar fixa com links para “Página inicial” e “Lista de tags”
  - card central com lista de tarefas ou estado vazio
  - páginas específicas para criar/editar/deletar tarefas e tags


## Tecnologias

- Python 3.11+
- Django 5
- HTML + CSS (estilos customizados em `static/tasks/custom.css`)


## Como rodar o projeto localmente

1. **Clonar o repositório**

```bash
git clone https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
cd SEU_REPOSITORIO
```

2. **Criar e ativar o ambiente virtual**

```bash
python -m venv .venv
source .venv/bin/activate  # macOS / Linux
# .venv\Scripts\activate   # Windows (PowerShell)
```

3. **Instalar dependências**

```bash
pip install -r requirements.txt
```

3. **Aplicar migrações**

```bash
python manage.py migrate
```

3. **Rodar o servidor**

```bash
python manage.py runserver
```

## Rotas Principais

•	/página inicial com a lista de tarefas

•	/tasks/create/ – criar nova tarefa

•	/tasks/<id>/update/ – editar tarefa

•	/tasks/<id>/delete/ – excluir tarefa

•	/tasks/<id>/toggle/ – alternar status concluída/pendente

•	/tags/ – lista de tags (com tabela, botões de Update/Delete e botão Add)

•	/tags/create/ – criar nova tag

•	/tags/<id>/update/ – editar tag

•	/tags/<id>/delete/ – excluir tag

**Estrutura Básica**

```bash
tasks/
  models.py        # modelos Task e Tag
  forms.py         # formulários de Task e Tag
  views.py         # views baseadas em classe + toggle de conclusão
  urls.py          # rotas do app
  templates/
    tasks/
      base.html
      task_list.html
      task_form.html
      task_confirm_delete.html
      tag_list.html
      tag_form.html
      tag_confirm_delete.html
  static/
    tasks/
      custom.css   # estilos do layout
```

## Testes

Se o projeto tiver testes configurados:
```bash
python manage.py test
```

```markdown
Branch de desenvolvimento: `develop`.
```
