# CRUD (Flask + SQLite3)
Este repositório serve como "template" para uma pequena aula de Flask e SQLite focada em máquinas com o Windows instalado.

Para a construção dos HTML, foi utilizado o Bootstrap e funcionalidades do Jinja2 (motor de renderização de HTML do Flask).

Antes de começar, aqui está uma explicação para a palavra CRUD:
- **C**reate (Criar): Cadastrar novos usuários.
- **R**ead (Ler): Ver a lista de todos os usuários cadastrados.
- **U**pdate (Atualizar): Mudar informações de um usuário.
- **D**elete (Deletar): Apagar um usuário do sistema.
---
## Preparação do CRUD
Para preparar o projeto, faça os seguintes passos:
1. Clone o repositório:
```bash
git clone https://github.com/y3Enzo/crud-pra-aulinha.git
```

2. Crie um ambiente virtual (venv):
```bash
python -m venv .venv
```

3. Ative o venv:
```bash
.venv\Scripts\activate
```
- Caso ao tentar ativar o venv apareça o erro:
```bash
& : O arquivo <caminho do repositório clonado>\.venv\Scripts\Activate.ps1 não pode ser carregado porque a execução de scripts foi desabilitada neste sistema. Para obter mais informações, consulte 
about_Execution_Policies em https://go.microsoft.com/fwlink/?LinkID=135170.
No linha:1 caractere:3
+ & <caminho do repositório clonado>/.venv/Scripts/Acti ...
+   ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : ErrodeSegurança: (:) [], PSSecurityException
    + FullyQualifiedErrorId : UnauthorizedAccess
```
- Execute o seguinte comando (vai permitir a ativação apenas na sessão atual do terminal):
```bash
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
```
- Agora execute o comando de ativação do venv novamente:
```bash
.venv\Scripts\activate
```
4. Instale o Flask:
```bash
pip install Flask
```
---
## Execução do programa
Para rodar o código Flask, execute no terminal:
```bash
flask --app app run
```
Utilize --debug no final do comando se quiser que as mensagens de erro apareçam no navegador.

---
## Estrutura Final
Ao finalizar o CRUD, seu projeto deve parecer-se com isso:
```bash
├── .venv                           # Ambiente virtual do Python
├── templates/                      # Arquivos HTML
│   ├── base.html           
│   ├── cadastrar.html
│   ├── lista_de_usuarios.html
│   ├── lista_de_usuarios.html
├── app.py                          # Código do Flask
├── banco.db                        # Banco de dados SQLite3
├── banco.py                        # Código para o banco de dados
```
---
## Modo Escuro
Caso queira que sua página fique em modo escuro, na linha 2 em templates/base.html deixe:
```bash
<html lang="pt-br" data-bs-theme="dark">
```
---
## Links Úteis
- Documentação oficial do Flask: https://flask.palletsprojects.com/en/stable/
- Documentação oficial do Bootstrap: https://getbootstrap.com/docs/5.3/getting-started/introduction/
- Documentação do SQLite3: https://docs.python.org/3/library/sqlite3.html