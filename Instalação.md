**Clonar o repositório:**  
`git clone https://github.com/RobertsonWeb/din-din.git`

**Acessar o repositório:**  
`cd din-din`

**Criar a virtualenv:**  
`virtualenv venv`

**Ativar a virtualenv:**  
`source venv bin/activate`

**Instalar:**  
`pip install -r requirements.txt`

**Aplicar as migrações no banco de dados:**  
`python managet.py migrate`

**Criar seu usuário e senha para acessar o sistema:**  
`python manage.py syncdb`  
_quando solicitado informe seu usuário e sua senha._

**Rodar o sistema no servidor de desenvolvimento Django:**  
`python manage.py runserver`  
_Acessar através do browser em http://localhost:8000 e infomar o usuário e a senha que você criou._  
