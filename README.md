# Projetos de Banco de Dados — MySQL

Projetos acadêmicos de Pedro Henrique Oliveira Linhares, estudante de Ciência da Computação na UDF, para praticar modelagem relacional, criação de tabelas, integridade referencial e consultas SQL.

## Projetos

| Projeto | Banco | Conteúdo |
| --- | --- | --- |
| [Loja Somy](./loja-somy/) | `db_loja_somy` | 12 tabelas, dados de demonstração, consultas, validação de estoque com trigger e consulta de estoque baixo com procedure |
| [Fórmula 1](./formula-1/) | `db_formula_1` | 5 tabelas, dados de exercício, relacionamentos, filtros, junções e médias salariais |

## Conceitos praticados

- DDL: `CREATE DATABASE`, `CREATE TABLE` e `ALTER TABLE`.
- DML: `INSERT` e `UPDATE`.
- Integridade: `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL` e `UNIQUE`.
- Consultas: filtros, ordenação, junções, agrupamentos e funções de agregação.
- Programação no banco: `TRIGGER`, `PROCEDURE` e `SIGNAL` no projeto Somy.

## Como estudar e executar

1. Tenha um servidor MySQL e um cliente, como o MySQL Workbench.
2. Leia o README do projeto escolhido e suas observações.
3. Abra `loja-somy/sql/loja_somy.sql` ou `formula-1/sql/formula_1.sql`.
4. Use uma instância de estudos em que o banco correspondente ainda não exista.
5. Execute por blocos, na ordem do arquivo, conferindo as mensagens do cliente.

Os projetos são independentes. Os scripts não são preparados para reexecução integral no mesmo banco: a criação de objetos e a repetição de inserções podem gerar conflitos.

## Estado da revisão

A coluna `cod_pais` foi corrigida na consulta da Alemanha no projeto F1. Os cadastros pessoais e empresariais de exemplo da Somy foram substituídos por identificadores fictícios, com e-mails em `example.com`.

A revisão não equivale a uma validação integral em servidor MySQL. As pendências e os testes didáticos estão descritos nos READMEs de cada projeto. A versão mínima compatível do MySQL ainda não foi confirmada por execução.

A substituição dos dados no arquivo atual não remove versões anteriores do histórico de commits.
