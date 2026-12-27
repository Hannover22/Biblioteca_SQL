# 📚 Biblioteca SQL

Projeto de banco de dados relacional desenvolvido utilizando **Microsoft SQL Server e T-SQL**, com o objetivo de implementar um sistema de gerenciamento de biblioteca, incluindo controle de usuários, livros, empréstimos e devoluções.

## 📋 Sobre o projeto

O Biblioteca SQL é um projeto desenvolvido para praticar conceitos de modelagem e programação de bancos de dados relacionais.

O sistema permite estruturar informações de usuários, telefones, livros e autores, além de implementar mecanismos para controlar empréstimos, prazos de devolução e disponibilidade de exemplares.

A implementação utiliza constraints, relacionamentos, triggers e stored procedures para organizar os dados e automatizar operações do banco.

## 🛠️ Tecnologias utilizadas

- **Microsoft SQL Server** – Sistema gerenciador de banco de dados.
- **T-SQL** – Linguagem utilizada para criação e manipulação dos dados.
- **SQL Server Management Studio (SSMS)** – Ferramenta para gerenciamento e execução dos scripts.

## 🏗️ Estrutura do banco de dados

O banco de dados `BIBLIOTECA_5BY5_GABRIELCARAMORI` possui seis tabelas principais:

| Tabela | Descrição |
|---|---|
| `USUARIO` | Armazena os dados dos usuários cadastrados. |
| `FONE` | Armazena os telefones associados aos usuários. |
| `LIVRO` | Armazena informações dos livros e suas quantidades disponíveis. |
| `AUTOR` | Armazena os dados dos autores. |
| `AUTOR_LIVRO` | Estabelece o relacionamento entre autores e livros. |
| `EMPRESTIMO` | Registra os empréstimos e suas informações de devolução. |

### Relacionamentos

- Um usuário pode possuir vários telefones diferentes.
- Um autor pode estar relacionado a vários livros.
- Um livro pode estar relacionado a vários autores.
- Um usuário pode possuir registros de empréstimos.
- Um livro pode possuir vários registros de empréstimos.

## ⚙️ Automação e regras de negócio

O projeto utiliza triggers e stored procedures para automatizar operações e controlar os empréstimos.

### Trigger

**EMPRESTA_LIVRO**

Executada após a inserção de um empréstimo (`AFTER INSERT`).

Responsabilidades:

- Verificar a situação do usuário.
- Atualizar a quantidade disponível do livro.
- Definir a situação do empréstimo como `ATIVO`.
- Calcular a data prevista de devolução utilizando `DATEADD`.
- Atualizar a situação do usuário para `EMPRESTADO`.

### Stored Procedures

**ATUALIZA_STATUS**

Recebe o identificador de um empréstimo e verifica o tempo transcorrido desde a data do empréstimo.

- Utiliza `DATEDIFF` para calcular a diferença entre datas.
- Utiliza `GETDATE()` para obter a data atual.
- Atualiza a situação do usuário para `DEVENDO` quando o prazo de sete dias é atingido.

**DEVOLVE_LIVRO**

Recebe o identificador do empréstimo e realiza as operações de devolução:

- Atualiza a situação do empréstimo para `DEVOLVIDO`.
- Registra a data de devolução utilizando `GETDATE()`.
- Incrementa a quantidade disponível do livro.
- Atualiza a situação do usuário para `LIVRE`.

## 📚 Conceitos SQL aplicados

- Criação e gerenciamento de bancos de dados.
- Modelagem de bancos de dados relacionais.
- Chaves primárias e estrangeiras.
- Constraints `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE` e `DEFAULT`.
- Relacionamentos entre tabelas.
- Stored Procedures.
- Triggers.
- Operações `INSERT`, `UPDATE` e `SELECT`.
- Variáveis e estruturas condicionais.
- Funções de manipulação de datas (`GETDATE`, `DATEADD` e `DATEDIFF`).

## 🚀 Como executar

### Pré-requisitos

- Microsoft SQL Server instalado e em execução.
- SQL Server Management Studio (SSMS).

### Instalação

1. Clone o repositório:

   ```bash
   git clone https://github.com/Hannover22/Biblioteca_SQL.git
   ```

2. Abra o SQL Server Management Studio.

3. Conecte-se à sua instância do SQL Server.

4. Abra o arquivo `Biblioteca5by5.sql`.

5. Execute o script utilizando a tecla `F5` ou o botão **Executar**.

6. O banco de dados `BIBLIOTECA_5BY5_GABRIELCARAMORI` será criado juntamente com suas tabelas, trigger e stored procedures.

## 🎯 Objetivos de aprendizado

- Desenvolver conhecimentos em SQL Server e T-SQL.
- Compreender a modelagem de bancos de dados relacionais.
- Implementar relacionamentos e integridade referencial.
- Automatizar operações utilizando triggers.
- Criar stored procedures para executar regras de negócio.
- Trabalhar com funções de manipulação de datas.
- Desenvolver mecanismos de controle de empréstimos e devoluções.

## 👨‍💻 Autor

Desenvolvido por [Hannover22](https://github.com/Hannover22)
