# **MovieCatalog**

---

## 📌 Descrição

O **MovieCatalog** é uma aplicação desenvolvida em **Django** com suporte a **MySQL** e **Docker**, voltada para o gerenciamento e exibição de filmes.
A plataforma permite organizar, cadastrar e consultar filmes de forma prática, com foco em uma estrutura escalável e de fácil manutenção.

Este repositório contém a configuração do ambiente, dependências e instruções para execução em desenvolvimento.

---

## ⚙️ Instalação e Configuração do Ambiente

### 🔹 Banco de Dados

Você pode utilizar o MySQL via **WorkBench** externo ou rodar via **Docker** com as seguintes configurações:

```yaml
'NAME': 'moviecatalog',
'USER': 'root',
'PASSWORD': '1234',
'PORT': '3306',
'HOST': 'localhost'