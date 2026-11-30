# ADR-004: Usar SQLite como banco de dados

**Status:** Aceita

## Contexto
O projeto é acadêmico e deve executar seguindo apenas os passos do README, sem instalar servidor de banco de dados.

## Decisão
Usar o módulo `sqlite3` da biblioteca padrão do Python. O arquivo `pessoas.db` é criado automaticamente na primeira execução, com a coluna `cpf` marcada como `UNIQUE`.

## Consequências
- (+) Nenhuma instalação extra; os dados persistem entre execuções.
- (+) A restrição `UNIQUE` é uma segunda proteção contra CPF duplicado, além da validação no serviço.
- (−) Não é indicado para muitos acessos de escrita simultâneos.

**Requisitos relacionados:** RF03, RN03, RNF01.
