# ADR-003: Injetar dependências no composition root (app.py)

**Status:** Aceita

## Contexto
O `PessoaService` precisa de um repositório e o controller precisa do serviço. Se cada classe criasse suas dependências, não seria possível trocar o SQLite pela memória nos testes.

## Decisão
A função `criar_app(repositorio=None)` em `app.py` é o único ponto que conhece as classes concretas: cria `SqlitePessoaRepository` (ou usa o repositório recebido), injeta no `PessoaService` pelo construtor e injeta o serviço em `criar_blueprint(service)`. Não é usado container de injeção de dependência.

## Consequências
- (+) Os testes chamam `criar_app(MemoryPessoaRepository())` e testam o fluxo HTTP completo sem banco em disco.
- (+) Para trocar a persistência basta alterar uma linha do `app.py`.
- (−) As dependências são montadas manualmente; em sistemas maiores isso cresce.

**Requisitos relacionados:** RNF02.
