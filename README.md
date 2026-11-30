# Sistema-de-Adocao-Mundo-Animal
Projeto Integrador — Sistema de Adoção Mundo Animal

## Sobre o projeto

Este repositório reúne as três etapas do Projeto Integrador, desenvolvido com o objetivo de aplicar conhecimentos de levantamento de requisitos, documentação técnica, modelagem de dados e implementação de bancos de dados relacionais.

O projeto consiste no desenvolvimento da estrutura de dados do **Mundo Animal**, um sistema idealizado para auxiliar organizações não governamentais (ONGs) no gerenciamento de animais disponíveis para adoção, no cadastro de usuários interessados e no acompanhamento das solicitações de adoção.

## Etapa 1 — Levantamento de requisitos e documentação técnica

Na primeira etapa, realizei o planejamento e a definição do escopo do sistema, identificando as necessidades do negócio e estabelecendo os requisitos necessários para sua implementação.

As atividades desenvolvidas incluíram:

- Definição do problema e da solução proposta;
- Identificação dos usuários do sistema;
- Levantamento de requisitos funcionais e não funcionais;
- Definição das regras de negócio;
- Identificação das informações necessárias para armazenamento;
- Elaboração da documentação técnica do projeto.

Essa etapa estabeleceu a base para a estruturação e implementação do banco de dados.

## Etapa 2 — Modelagem do banco de dados

Na segunda etapa, utilizei os requisitos levantados anteriormente para desenvolver a estrutura relacional do banco de dados, utilizando o MySQL Workbench.

Foram definidas três entidades principais:

- **USUARIO:** armazenamento dos dados dos usuários;
- **ANIMAL:** armazenamento das informações dos animais cadastrados;
- **SOLICITACAO_ADOCAO:** gerenciamento das solicitações de adoção, relacionando usuários e animais.

Durante essa etapa, desenvolvi:

- Modelagem do banco de dados relacional;
- Diagrama Entidade-Relacionamento (DER);
- Definição dos atributos e tipos de dados;
- Definição das chaves primárias e estrangeiras;
- Estabelecimento dos relacionamentos e suas cardinalidades;
- Estruturação da integridade referencial entre as tabelas.

## Etapa 3 — Implementação e manipulação do banco de dados

Na terceira etapa, transformei a modelagem desenvolvida anteriormente em uma implementação utilizando SQL e MySQL.

Foram elaborados scripts para criação, povoamento, consulta, atualização e exclusão de registros do banco de dados.

| Comando SQL | Finalidade |
|---|---|
| `CREATE DATABASE` | Criação do banco de dados |
| `CREATE TABLE` | Criação das tabelas e seus relacionamentos |
| `INSERT INTO` | Inserção de registros |
| `SELECT` | Consulta dos dados armazenados |
| `WHERE` | Filtragem de registros |
| `UPDATE` | Atualização de informações |
| `DELETE` | Exclusão de registros |

Também foram realizadas operações para demonstrar o funcionamento da estrutura relacional e a manipulação dos dados, respeitando as dependências entre as tabelas e a integridade referencial.

## Tecnologias e ferramentas utilizadas

- SQL;
- MySQL;
- MySQL Workbench;
- Diagramas Entidade-Relacionamento (DER);
- Modelagem de bancos de dados relacionais;
- Documentação técnica de software;
- Git e GitHub.

## Competências desenvolvidas

- Levantamento e análise de requisitos;
- Definição de regras de negócio;
- Documentação técnica;
- Modelagem de dados;
- Estruturação de bancos de dados relacionais;
- Integridade referencial;
- Desenvolvimento de scripts SQL;
- Operações CRUD (Create, Read, Update e Delete).

## Considerações finais

O desenvolvimento deste Projeto Integrador permitiu aplicar, de maneira prática e progressiva, os conhecimentos adquiridos ao longo das unidades curriculares, desde a identificação das necessidades do negócio até a implementação e manipulação de um banco de dados relacional.

O resultado é uma estrutura de dados que poderá servir como base para o desenvolvimento futuro de uma aplicação completa de gerenciamento de adoções de animais.
