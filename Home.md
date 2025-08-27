
---

## # 🏦 Simulação Bancária com FastAPI e PostgreSQL

Bem-vindo à Wiki do projeto **Simulação Bancária**!
Esta aplicação web simula as operações básicas de um sistema bancário, servindo como prática de integração entre **FastAPI**, **PostgreSQL** e **frontend com templates Jinja2**.

---

## 📌 Funcionalidades

* **Criação de Contas**: Registo de novos titulares com conta bancária.
* **Consulta de Saldo e Histórico**: Visualização detalhada do saldo e histórico completo de transações.
* **Depósito e Saque**: Formulários para operações financeiras.
* **Atualização de Dados**: Alteração do nome do titular.
* **Exclusão de Contas**: Remoção permanente da conta e histórico.
* **Validações**: Bloqueio de saque com saldo insuficiente.

---

## 🛠️ Tecnologias Utilizadas

**Backend**

* Python 3.9+
* FastAPI
* Uvicorn

**Banco de Dados**

* PostgreSQL
* SQLAlchemy

**Frontend**

* Jinja2
* HTML5 & CSS3

---

## 📂 Estrutura do Projeto

```bash
simulacao_bancaria/
├── controllers/
│   ├── api_controller.py   # Endpoints da API REST (JSON)
│   └── web_controller.py   # Rotas da interface web (HTML)
│
├── static/css/styles.css   # Estilos da interface
├── templates/              # Templates HTML
├── crud.py                 # Operações CRUD no banco
├── database.py             # Conexão com PostgreSQL
├── main.py                 # Ponto de entrada
├── models.py               # Definição ORM (SQLAlchemy)
├── schemas.py              # Validação (Pydantic)
└── requirements.txt        # Dependências
```

---

## 🚀 Como Executar

1. **Pré-requisitos**

   * Python 3.9+
   * PostgreSQL ativo
   * Git (opcional)

2. **Clone o repositório**

```bash
git clone https://github.com/seu-utilizador/seu-repositorio.git
cd seu-repositorio
```

3. **Crie o ambiente virtual e instale dependências**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

4. **Configure o banco**

   * Crie o banco no PostgreSQL (ex: `banco_fastapi`)
   * Atualize a string de conexão no arquivo `database.py`

5. **Execute a aplicação**

```bash
uvicorn main:app --reload
```

6. **Acesse no navegador**

* Interface Web → [http://127.0.0.1:8000/](http://127.0.0.1:8000)
* Documentação da API → [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

---

## 📑 Páginas desta Wiki

* [[Arquitetura do Projeto](https://chatgpt.com/c/Arquitetura)](./Arquitetura)
* [[Endpoints da API](https://chatgpt.com/c/Endpoints)](./Endpoints)
* [[Guia de Instalação](https://chatgpt.com/c/Instalacao)](./Instalacao)
* [[Contribuindo](https://chatgpt.com/c/Contribuindo)](./Contribuindo)

---

