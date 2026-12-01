# Loja Somy — Banco de Dados

Projeto acadêmico de uma loja de videogames que comercializa consoles, jogos e acessórios. O banco reúne cadastros, vendas, receitas, despesas e reposições de produtos.

**Banco:** `db_loja_somy`  
**Script:** [sql/loja_somy.sql](./sql/loja_somy.sql)

## Estrutura e relacionamentos

| Área | Tabelas | Relação principal |
| --- | --- | --- |
| Equipe | `tb_cargos`, `tb_funcionario` | O funcionário referencia um cargo |
| Catálogo | `tb_produtos`, `tb_console`, `tb_jogos`, `tb_acessorios` | Cada tabela de categoria usa o identificador do produto como PK e FK |
| Compras | `tb_fornecedor`, `tb_reposicao` | A reposição referencia produto, fornecedor e funcionário |
| Vendas | `tb_cliente`, `tb_vendas` | A venda referencia cliente, produto e funcionário |
| Financeiro | `tb_receita`, `tb_despesas` | A receita referencia uma venda; a despesa referencia um fornecedor |

São 12 tabelas. Cada registro de `tb_vendas` referencia um único produto. As categorias compartilham a identificação de `tb_produtos`; o script não estabelece uma regra que obrigue todo produto a pertencer a exatamente uma categoria.

## Roteiro de execução

1. Criação do banco e das tabelas.
2. Inserção dos dados de demonstração.
3. Inclusão do campo `sexo` nos funcionários e atualizações de dados e estoque.
4. Consultas básicas, numeradas de 1 a 10.
5. Consultas intermediárias, numeradas de 11 a 20.
6. Criação da trigger `trg_verificar_estoque` e execução isolada do teste de venda.
7. Criação da procedure `sp_estoque_baixo` e chamada `CALL sp_estoque_baixo(5)`.

Execute os blocos em ordem em um banco de estudos novo. O script desativa `SQL_SAFE_UPDATES` na sessão; registre o valor anterior se precisar restaurá-lo ao terminar. As rotinas usam `DELIMITER`, portanto utilize um cliente que interprete essa diretiva.

## Consultas para estudo e apresentação

| Bloco | Exemplo | Conceito |
| --- | --- | --- |
| Básico | Clientes em ordem alfabética | `SELECT` e `ORDER BY` |
| Intermediário | Total de funcionários por cidade | `COUNT` e `GROUP BY` |
| Intermediário | Funcionários e salários por cargo | `INNER JOIN` e filtros |
| Intermediário | Vendas com cliente, produto, categoria e vendedor | Múltiplas junções e `UNION ALL` |
| Intermediário | Despesas por fornecedor | `COUNT`, `AVG`, `MAX`, `MIN` e `SUM` |

## Trigger: proteção de estoque

`trg_verificar_estoque` é executada antes de cada inserção em `tb_vendas`. Ela consulta o estoque do produto e emite um erro com `SIGNAL` quando a quantidade solicitada é maior que a disponível.

O script zera o estoque do produto `10001013` e depois tenta vender uma unidade no registro `900001`. O resultado esperado desse teste é a rejeição da venda com a mensagem de estoque insuficiente. Execute esse INSERT isoladamente: dependendo do cliente, o erro pode interromper a execução antes da criação da procedure.

A trigger faz a verificação de quantidade disponível; ela não reduz automaticamente o estoque, não gera receita e não contém validação explícita de quantidade positiva.

## Procedure: consulta de estoque baixo

`sp_estoque_baixo(IN limite INT)` reúne consoles, jogos e acessórios com estoque menor que o limite informado, ordenando pela quantidade. `CALL sp_estoque_baixo(5)` busca produtos dessas categorias com menos de cinco unidades. A rotina consulta dados e não modifica o estoque.

## Dados e validação

Os nomes, CPFs, CNPJs, telefones, e-mails e endereços dos cadastros foram substituídos por exemplos fictícios. Os documentos são deliberadamente inválidos e os e-mails usam `example.com`. Versões antigas podem continuar no histórico do GitHub.

Não houve execução integral em servidor MySQL nesta revisão. Resultados numéricos e capturas de execução devem ser acrescentados somente depois de testes reais.
