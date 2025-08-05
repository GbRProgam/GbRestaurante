# 🍽️ Sistema de Gerenciamento de Restaurantes

Este é um projeto simples em Python que simula um sistema de gerenciamento de restaurantes no terminal. Desenvolvido com foco em boas práticas de programação e uso da Programação Orientada a Objetos (POO), ele utiliza apenas a biblioteca padrão `os` para manipulação do terminal (como limpar a tela).

## ✨ Funcionalidades

- ✅ Cadastro de novos restaurantes  
- 📋 Listagem de restaurantes cadastrados  
- 🔁 Alternar o status (ativo/inativo) de um restaurante  
- 🚪 Opção de sair da aplicação  

## 📦 Tecnologias utilizadas

- **Linguagem**: [Python 3.x](https://www.python.org/)
- **Biblioteca padrão**: `os` (para limpar a tela)

## 📂 Estrutura dos Dados

Os restaurantes são armazenados em uma lista de dicionários com a seguinte estrutura:

```python
restaurantes = [
    {'nome': 'Praça', 'categoria': 'Japonesa', 'ativo': False},
    {'nome': 'Pizza Suprema', 'categoria': 'Pizza', 'ativo': True},
    ...
]

```
##  Autores

Projeto realizado com a instrução Escola de Programação Alura através dos professores **Guilherme Lima** e **Laís Urano**