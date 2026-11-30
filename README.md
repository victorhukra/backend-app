# API da Loja

Aplicação Flask com API JSON e banco de dados MySQL.

## 1. Preparar o banco de dados

1. Inicie o MySQL.
2. Abra `database/database.sql` no MySQL Workbench e execute o script para criar o banco `loja` e inserir os dados de exemplo.

> Atenção: esse script apaga e recria as tabelas `produtos` e `usuarios`. Use-o apenas quando puder substituir os dados existentes.

## 2. Instalar as dependências

No terminal, dentro da pasta do projeto, crie e ative um ambiente virtual:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Instale as bibliotecas usadas pela aplicação:

```powershell
pip install Flask mysql-connector-python
```

## 3. Iniciar a aplicação

Defina uma chave para a sessão e inicie o servidor:

```powershell
$env:FLASK_SECRET_KEY = "coloque-aqui-uma-chave-secreta-longa"
python app.py
```

Ao conectar ao banco, o programa solicitará a senha do MySQL no terminal. No código atual, a conexão usa o usuário `root`, o host `127.0.0.1` e a porta `3306`.

Abra <http://127.0.0.1:3000> no navegador. Mantenha o terminal aberto enquanto estiver usando a aplicação.

## Funcionalidades

- Criar uma conta e entrar/sair da sessão.
- Consultar e pesquisar usuários e produtos.
- Cadastrar produtos após entrar na conta.

## Rotas principais

| Método | Rota | Uso |
| --- | --- | --- |
| `POST` | `/api/usuarios` | Cadastrar usuário |
| `GET` | `/api/usuarios?nome=ana&pagina=1` | Listar e pesquisar usuários |
| `GET` | `/api/usuarios/<id>` | Consultar usuário e seus produtos |
| `POST` | `/api/sessoes` | Entrar |
| `GET` | `/api/sessoes` | Consultar sessão atual |
| `DELETE` | `/api/sessoes` | Sair |
| `GET` | `/api/produtos?nome=mouse&pagina=1` | Listar e pesquisar produtos |
| `GET` | `/api/produtos/<id>` | Consultar produto |
| `POST` | `/api/produtos` | Cadastrar produto (requer login) |
