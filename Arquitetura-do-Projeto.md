
---

# 🏗️ Arquitetura do Projeto

A aplicação foi desenvolvida com uma arquitetura inspirada no padrão **MVC (Model-View-Controller)**, com o objetivo de **separar responsabilidades** e tornar o código mais **organizado, escalável e fácil de manter**.

---

## 🔹 Padrão MVC

### **Model (Modelo)**

* Representa a camada de dados e a lógica de negócios.
* Responsável por interagir com o banco de dados.
* No projeto, é composto pelos ficheiros:

  * `models.py`
  * `schemas.py`
  * `crud.py`
  * `database.py`

---

### **View (Visão)**

* É a camada de apresentação, responsável por **exibir os dados ao utilizador**.
* No projeto, corresponde aos ficheiros **HTML** na pasta `templates/`, renderizados pelo **Jinja2**.

---

### **Controller (Controlador)**

* Atua como intermediário entre a View e o Model.
* Recebe os pedidos do utilizador, comunica com o **Model** para obter os dados e decide qual **View** apresentar.
* Representado pelos ficheiros da pasta `controllers/`.

---

## 🔹 Detalhe dos Ficheiros e Pastas

### **main.py**

É o coração e ponto de entrada da aplicação. Responsabilidades:

* Iniciar a aplicação **FastAPI**
* Criar as tabelas no banco de dados ao iniciar (baseado em `models`)
* Ligar os roteadores dos `controllers` à aplicação principal
* Servir ficheiros estáticos (CSS)

---

### **database.py**

* Configura e gere a conexão com o banco de dados **PostgreSQL** usando o **SQLAlchemy**
* Define a **URL de conexão**
* Cria o **engine** do SQLAlchemy
* Fornece a função `get_db` que entrega uma sessão do banco de dados a cada pedido e a fecha no final

---

### **models.py**

* Define a estrutura das tabelas do banco como **classes Python** usando **SQLAlchemy ORM**
* Qualquer alteração aqui reflete-se na estrutura do banco de dados

---

### **schemas.py**

* Define a **forma dos dados** que entram e saem da API com **Pydantic**
* Garante validação automática dos dados → API mais robusta e segura

---

### **crud.py**

* Contém as funções de operações no banco de dados (**Create, Read, Update, Delete**)
* Isola a lógica de acesso a dados, mantendo os **controllers** mais limpos

---

### **controllers/**

Pasta que define as **rotas (endpoints)** da aplicação:

* **web\_controller.py** → Lida com pedidos da interface web (formulários + páginas HTML)
* **api\_controller.py** → Lida com pedidos da API REST (JSON)

---

### **templates/**

* Contém os ficheiros **HTML** da interface do utilizador

---

### **static/**

* Contém os ficheiros estáticos:

  * CSS
  * JavaScript
  * Imagens
* Servidos diretamente ao navegador

---


