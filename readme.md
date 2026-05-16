📘 Personal Journal API

Sistema de autenticação JWT com Django REST Framework para um diário pessoal seguro e isolado por usuário.

📖 Sobre o Projeto

O Personal Journal API é uma API REST desenvolvida com Python, Django e Django REST Framework (DRF) que implementa um sistema completo de autenticação utilizando JWT (JSON Web Tokens) através da biblioteca SimpleJWT.

O principal objetivo do projeto é garantir um ambiente seguro onde cada usuário possa:

Criar suas próprias anotações
Visualizar apenas seus dados
Editar registros pessoais
Excluir entradas do diário

Toda a estrutura foi projetada com foco em segurança, isolamento de dados e controle de acesso por autenticação.

🚀 Funcionalidades
🔐 Autenticação JWT
Registro de Usuários

POST /api/auth/register/

Criação de novas contas com senha protegida utilizando o sistema de hashing nativo do Django.

Login e Geração de Tokens

POST /api/auth/login/

Retorna:

Access Token
Duração curta (60 minutos)
Utilizado para autenticar requisições
Refresh Token
Duração longa (7 dias)
Utilizado para renovar o Access Token
Renovação de Token

POST /api/auth/refresh/

Permite obter um novo Access Token sem necessidade de realizar login novamente.

📔 Gestão do Diário
🔒 Isolamento de Dados

Cada usuário possui acesso exclusivo às próprias entradas do diário.

Implementado através de:

get_queryset() filtrando por usuário autenticado
Permissão customizada IsOwner
😊 Rastreamento Emocional

As entradas possuem um campo mood com opções limitadas:

happy
neutral
sad
🕒 Metadados Automáticos

O campo created_at é preenchido automaticamente pelo servidor e é somente leitura.

🛠️ Tecnologias Utilizadas
Python 3.x
Django
Django REST Framework
djangorestframework-simplejwt
SQLite
📦 Instalação do Projeto
1️⃣ Clonar o Repositório
git clone https://github.com/seu-usuario/personal-journal-api.git

cd personal-journal-api
2️⃣ Criar Ambiente Virtual
Windows (PowerShell)
python -m venv venv

venv\Scripts\Activate.ps1
Linux / macOS
python3 -m venv venv

source venv/bin/activate
3️⃣ Instalar Dependências
pip install -r requirements.txt
4️⃣ Executar Migrações
python manage.py makemigrations

python manage.py migrate
5️⃣ Criar Superusuário
python manage.py createsuperuser
6️⃣ Iniciar Servidor
python manage.py runserver

A aplicação estará disponível em:

http://127.0.0.1:8000/
🗺️ Endpoints da API
Método	Endpoint	Descrição	Permissão
POST	/api/auth/register/	Registrar usuário	Pública
POST	/api/auth/login/	Login e geração de tokens	Pública
POST	/api/auth/refresh/	Renovar Access Token	Pública
GET	/api/entries/	Listar entradas do usuário	Autenticado
POST	/api/entries/	Criar entrada	Autenticado
GET	/api/entries/{id}/	Detalhar entrada	Dono do registro
PUT	/api/entries/{id}/	Atualizar entrada	Dono do registro
PATCH	/api/entries/{id}/	Atualização parcial	Dono do registro
DELETE	/api/entries/{id}/	Excluir entrada	Dono do registro
🧪 Exemplos de Uso
🔹 Registro de Usuário
Request
POST /api/auth/register/
Content-Type: application/json
{
  "username": "maria",
  "email": "maria@email.com",
  "password": "senha1234"
}
Response
{
  "id": 1,
  "username": "maria",
  "email": "maria@email.com"
}
🔹 Login
Request
POST /api/auth/login/
Content-Type: application/json
{
  "username": "maria",
  "password": "senha1234"
}
Response
{
  "refresh": "seu_refresh_token",
  "access": "seu_access_token"
}
🔹 Criar Entrada no Diário
Request
POST /api/entries/
Authorization: Bearer seu_access_token
Content-Type: application/json
{
  "title": "Minha primeira entrada",
  "content": "Hoje foi um ótimo dia.",
  "mood": "happy"
}
Response
{
  "id": 1,
  "author": "maria",
  "title": "Minha primeira entrada",
  "content": "Hoje foi um ótimo dia.",
  "mood": "happy",
  "created_at": "2026-05-15T23:00:00Z"
}
🔹 Listar Entradas
Request
GET /api/entries/
Authorization: Bearer seu_access_token
Response
[
  {
    "id": 1,
    "author": "maria",
    "title": "Minha primeira entrada",
    "content": "Hoje foi um ótimo dia.",
    "mood": "happy",
    "created_at": "2026-05-15T23:00:00Z"
  }
]
🔹 Erro de Autenticação
Request
GET /api/entries/
Response
{
  "detail": "As credenciais de autenticação não foram fornecidas.",
  "code": "not_authenticated"
}
🔐 Segurança em Produção

Antes de realizar o deploy da aplicação, certifique-se de:

✅ Desativar DEBUG
DEBUG = False
✅ Utilizar Variáveis de Ambiente

Nunca exponha:

SECRET_KEY
Tokens
Credenciais do banco
✅ Utilizar HTTPS

JWTs devem trafegar exclusivamente sob HTTPS.

✅ Configurar ALLOWED_HOSTS
ALLOWED_HOSTS = ["seudominio.com"]
✅ Validar Configurações

Execute:

python manage.py check --deploy