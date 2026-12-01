# Fórmula 1 — Banco de Dados

Exercício acadêmico de banco relacional sobre países, equipes, pilotos, corridas e participações. Os registros servem ao estudo de SQL e não representam uma base oficial de temporadas ou salários.

**Banco:** `db_formula_1`  
**Script:** [sql/formula_1.sql](./sql/formula_1.sql)

## Estrutura

| Tabela | Finalidade e relacionamentos |
| --- | --- |
| `tb_paises` | Cadastro de países, identificado por `codigo` |
| `tb_equipes` | Cadastro de equipes, identificado por `sigla` |
| `tb_pilotos` | Pilotos vinculados a país e equipe |
| `tb_corridas` | Corridas vinculadas a país |
| `tb_participante` | Associação de piloto e corrida, com posição de largada |

## Roteiro de estudo

1. Criar o banco e as cinco tabelas.
2. Inserir os países, as equipes, os pilotos, as corridas e as participações.
3. Estudar filtros com `LIKE` e `IN` e junções entre pilotos e países.
4. Adicionar a coluna `salario` e atualizar os valores dos pilotos.
5. Consultar faixas de salário com `BETWEEN`, calcular médias com `AVG` e `TRUNCATE` e ordenar com `ORDER BY`.

Use um banco de estudos novo e execute os blocos na ordem do arquivo. As consultas salariais dependem da inclusão e do preenchimento da coluna `salario`.

## Estado da revisão

| Item | Situação atual |
| --- | --- |
| Consulta da Alemanha | A referência foi corrigida de `cod_país` para `cod_pais` |
| Participações | `num_piloto` continua como `AUTO_INCREMENT`, embora referencie um piloto existente; a tabela também não declara chave primária |
| Médias por país | Os rótulos de França e Itália continuam invertidos: código 2 corresponde à Itália e código 3 à França |
| Consulta final | O enunciado pede salários distintos, mas o SQL retorna nomes e salários sem `DISTINCT` |
| Validação | Execução integral em servidor MySQL ainda não realizada nesta revisão |

Esses pontos precisam permanecer visíveis na documentação enquanto o SQL mantiver esse comportamento. Como evolução do modelo, pode-se avaliar uma chave composta para piloto e corrida e retirar a geração automática do identificador de piloto em participações, após definir as regras do exercício.
