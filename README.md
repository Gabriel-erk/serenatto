# ☕ Serenatto — Cardápio Digital

O **Serenatto** é uma aplicação web desenvolvida em PHP que simula o sistema de cardápio digital de uma cafeteria. O projeto permite apresentar produtos organizados por categorias, além de disponibilizar uma área administrativa para gerenciar os itens exibidos no cardápio.

A aplicação foi desenvolvida com foco na prática de conceitos de PHP, integração com banco de dados, organização de código e operações CRUD.

## ✨ Funcionalidades

### Cardápio digital
- Exibição dos produtos disponíveis no cardápio.
- Organização dos produtos em duas categorias: Café e Almoço.
- Apresentação de nome, descrição, imagem e preço dos produtos.
- Carregamento dinâmico das informações armazenadas no banco de dados.

### Administração de produtos
- Listagem dos produtos cadastrados.
- Cadastro de novos produtos.
- Edição das informações de produtos existentes.
- Exclusão de produtos.
- Envio de imagens para os produtos.
- Geração de relatório em PDF.

## 🛠️ Tecnologias utilizadas

- **PHP:** desenvolvimento da aplicação e processamento das requisições no servidor.
- **PostgreSQL:** armazenamento e gerenciamento dos dados.
- **PDO:** conexão com o banco de dados e execução de operações SQL.
- **HTML5:** estruturação das páginas.
- **CSS3:** estilização e organização visual da interface.
- **JavaScript:** funcionalidades complementares da interface.
- **jQuery:** utilização de bibliotecas auxiliares.
- **Composer:** gerenciamento de dependências.
- **Dompdf:** geração de relatórios em PDF.

## 🏗️ Organização do projeto

O projeto utiliza uma organização baseada na separação de responsabilidades, dividindo modelos, repositórios e infraestrutura.

```text
serenatto/
│
├── crud-operations/    # Operações relacionadas ao CRUD
├── css/                # Arquivos de estilização
├── fonts/              # Fontes utilizadas no projeto
├── img/                # Imagens e arquivos visuais
├── js/                 # Scripts JavaScript
├── learning/           # Arquivos de estudo
│
├── src/
│   ├── Domain/
│   │   ├── Model/      # Modelos da aplicação
│   │   └── Repository/ # Contratos dos repositórios
│   │
│   └── Infrastructure/
│       ├── Persistence/ # Configuração da conexão
│       └── Repository/ # Implementações com PDO
│
├── admin.php
├── cadastrar-produto.php
├── editar-produto.php
├── index.php
├── gerador-relatorio.php
├── conteudo-pdf.php
├── composer.json
└── README.md
```

## ⚙️ Como executar o projeto

### Pré-requisitos

Antes de começar, certifique-se de possuir:

- PHP instalado.
- PostgreSQL instalado e em execução.
- Composer instalado.
- Extensão PDO para PostgreSQL habilitada no PHP.

### 1. Clone o repositório

```bash
git clone https://github.com/Gabriel-erk/serenatto.git
```

Entre no diretório:

```bash
cd serenatto
```

### 2. Instale as dependências

```bash
composer install
```

### 3. Configure o banco de dados

Crie um banco de dados no PostgreSQL para o projeto.

Em seguida, configure os parâmetros de conexão no arquivo responsável pela criação da conexão com o banco:

```text
src/Infrastructure/Persistence/ConnectionCreator.php
```

Certifique-se de informar corretamente o host, a porta, o nome do banco, o usuário e a senha.

> As tabelas necessárias também devem estar criadas no banco de dados.

### 4. Execute a aplicação

Na raiz do projeto, execute o servidor embutido do PHP:

```bash
php -S localhost:8000
```

Acesse o cardápio pelo navegador:

```text
http://localhost:8000
```

Para acessar a área administrativa:

```text
http://localhost:8000/admin.php
```

## 📚 Objetivos de aprendizagem

Este projeto também serviu como oportunidade para praticar e aprofundar conhecimentos em:

- Programação orientada a objetos com PHP.
- Organização de código e separação de responsabilidades.
- Utilização de interfaces e implementação de repositórios.
- Conexão e manipulação de dados com PDO.
- Operações CRUD (Create, Read, Update e Delete).
- Manipulação de formulários e envio de arquivos.
- Integração entre PHP e PostgreSQL.
- Gerenciamento de dependências com Composer.
- Geração de documentos PDF.

## 👨‍💻 Autor

Desenvolvido por **Gabriel Erick**.

[GitHub](https://github.com/Gabriel-erk)
