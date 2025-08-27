
---

Siga estes passos para configurar e executar o projeto no seu ambiente de desenvolvimento local.

---

## 🔹 1. Pré-requisitos

Antes de começar, garanta que você tem o seguinte software instalado:

* **Python**: Versão **3.9 ou superior**
* **PostgreSQL**: Servidor ativo
* **Git**: Para clonar o repositório (opcional)

---

## 🔹 2. Obter o Código

Clone o repositório do GitHub para a sua máquina local:

```bash
git clone https://github.com/seu-utilizador/seu-repositorio.git
cd seu-repositorio
```

---

## 🔹 3. Configurar o Ambiente Virtual

É uma boa prática usar um ambiente virtual para isolar as dependências do projeto.

```bash
# Criar o ambiente virtual na pasta .venv
python3 -m venv .venv

# Ativar no macOS/Linux
source .venv/bin/activate

# Ativar no Windows
.venv\Scripts\activate
```

📌 O seu terminal deverá agora mostrar `(.venv)` no início da linha.

---

## 🔹 4. Instalar as Dependências

Instale todas as bibliotecas Python necessárias com um único comando:

```bash
pip install -r requirements.txt
```

---

## 🔹 5. Configurar o Banco de Dados

### a) Criar a Base de Dados

No **pgAdmin** ou no **psql**, crie uma nova base de dados:

```sql
CREATE DATABASE banco_fastapi;
```

### b) Configurar a Conexão

Abra o ficheiro `database.py` e edite a string de conexão:

```python
# Exemplo
SQLALCHEMY_DATABASE_URL = "postgresql://postgres:sua_senha_aqui@localhost:5432/banco_fastapi"
```

⚠️ Substitua **`sua_senha_aqui`** pela senha do seu usuário `postgres`.

---

## 🔹 6. Executar a Aplicação

Com tudo configurado, inicie o servidor Uvicorn:

```bash
python3 -m uvicorn main:app --reload
```

📌 O servidor irá iniciar e recarregar automaticamente sempre que você salvar alterações no código.

---

## 🔹 7. Aceder à Aplicação

* **Interface Web** → [http://127.0.0.1:8000/](http://127.0.0.1:8000)
* **Documentação da API (Swagger UI)** → [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

---

👉 Agora você tem um **Guia de Instalação passo a passo** pronto para colar no Wiki do GitHub.

Quer que eu monte também uma página **Contribuindo.md** (com boas práticas de pull requests, issues e commits) para deixar o repositório ainda mais profissional?