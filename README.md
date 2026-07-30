# CRUD com Flask, sqlite e Bootstrap 

## Descrição
Este repositório serve como "template" para uma pequena aula de Flask e sqlite em máquinas com Windows.
Para preparar o projeto, faça os seguintes passos:
1. Clone o repositório:
```bash
git clone https://github.com/y3Enzo/crud-pra-aulinha.git
```

2. Crie um ambiente virtual (venv):
```bash
python -m venv venv
venv\Scripts\activate
```
Caso ao tentar ativar o venv apareça o erro:
```bash
& : O arquivo <caminho do repositório clonado>\.venv\Scripts\Activate.ps1 não pode ser carregado porque a execução de scripts foi desabilitada neste sistema. Para obter mais informações, consulte 
about_Execution_Policies em https://go.microsoft.com/fwlink/?LinkID=135170.
No linha:1 caractere:3
+ & <caminho do repositório clonado>/.venv/Scripts/Acti ...
+   ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : ErrodeSegurança: (:) [], PSSecurityException
    + FullyQualifiedErrorId : UnauthorizedAccess
```
Execute o seguinte comando:
```bash
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
```
Agora execute o comando de ativação do venv novamente.

3. Instale o Flask:
```bash
pip install Flask
```

Agora que seu ambiente está preparado, você pode começar a programar o CRUD.