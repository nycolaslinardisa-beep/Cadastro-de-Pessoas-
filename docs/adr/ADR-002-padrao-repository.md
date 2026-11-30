# ADR-002: Usar o padrão Repository com interface abstrata

**Status:** Aceita

## Contexto
O serviço não deve conhecer SQL. Os testes automatizados precisam executar sem depender de um banco de dados em disco.

## Decisão
Criar a classe abstrata `PessoaRepository` (`src/repositories/pessoa_repository.py`) com as operações `listar`, `obter`, `obter_por_cpf`, `salvar` e `excluir`, e duas implementações:
- `SqlitePessoaRepository` (uso real);
- `MemoryPessoaRepository` (testes).

## Consequências
- (+) A persistência pode ser substituída sem alterar o `PessoaService` (princípios O, L e D do SOLID).
- (+) Os testes do serviço executam em memória.
- (−) A busca é implementada em cada repositório e pode se comportar de forma diferente (o `LIKE` do SQLite e o `in` do Python não tratam maiúsculas/acentos da mesma forma).

**Requisitos relacionados:** RF02, RF03, RNF02.
