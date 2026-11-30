# Matriz de rastreabilidade

Tema 11 – Rastreabilidade de requisitos e decisões arquiteturais (ADR).

Liga cada requisito à decisão arquitetural que o orienta, ao componente que o implementa e ao teste que o verifica. As ADRs estão em [`docs/adr/`](adr/).

## Requisitos

| Código | Requisito |
|---|---|
| RF01 | Cadastrar pessoa |
| RF02 | Listar pessoas cadastradas |
| RF03 | Buscar pessoas por nome, CPF ou e-mail |
| RF04 | Editar o cadastro de uma pessoa |
| RF05 | Excluir uma pessoa |
| RN01 | Nome com no mínimo 3 caracteres |
| RN02 | CPF válido pelos dígitos verificadores |
| RN03 | CPF sem duplicidade |
| RN04 | E-mail em formato válido |
| RN05 | Telefone opcional, com 10 ou 11 dígitos |
| RN06 | Data de nascimento opcional, válida e não futura |
| RNF01 | Os dados permanecem salvos após reiniciar a aplicação |
| RNF02 | A persistência pode ser trocada sem alterar as regras de negócio |

## Matriz requisitos × decisões × componentes × testes

| Requisito | ADR | Componente | Teste (`tests/test_pessoa.py`) |
|---|---|---|---|
| RF01 | ADR-001, ADR-005 | `pessoa_controller.nova` → `PessoaService.cadastrar` → `PessoaRepository.salvar` | `test_cadastrar_e_listar`, `test_fluxo` |
| RF02 | ADR-001, ADR-002 | `pessoa_controller.listar` → `PessoaService.listar` → `PessoaRepository.listar` | `test_cadastrar_e_listar`, `test_fluxo` |
| RF03 | ADR-002, ADR-004 | `PessoaRepository.listar(busca)` | `test_cadastrar_e_listar` |
| RF04 | ADR-001, ADR-005 | `pessoa_controller.editar` → `PessoaService.atualizar` | `test_atualizar_e_excluir` |
| RF05 | ADR-001 | `pessoa_controller.excluir` → `PessoaService.excluir` → `PessoaRepository.excluir` | `test_atualizar_e_excluir`, `test_fluxo` |
| RN01 | ADR-005 | `PessoaService._validar` | `test_dados_invalidos` |
| RN02 | ADR-005 | `cpf_valido()` | `test_cpf`, `test_dados_invalidos`, `test_fluxo` |
| RN03 | ADR-004, ADR-005 | `PessoaService._validar` + `obter_por_cpf`; coluna `UNIQUE` | `test_cpf_duplicado` |
| RN04 | ADR-005 | `PessoaService._validar` | `test_dados_invalidos` |
| RN05 | ADR-005 | `PessoaService._validar` | `test_telefone` (adicionado após a análise) |
| RN06 | ADR-005 | `PessoaService._validar` | `test_data_nascimento` (adicionado após a análise) |
| RNF01 | ADR-004 | `SqlitePessoaRepository` | `test_sqlite_persiste` (adicionado após a análise) |
| RNF02 | ADR-002, ADR-003 | `PessoaRepository`; `app.criar_app(repositorio)` | `ServiceTest` e `HttpTest` usam `MemoryPessoaRepository` |

## Lacunas encontradas

A primeira versão da matriz mostrou 3 requisitos sem teste automatizado: RN05, RN06 e RNF01. Foram criados os testes `test_telefone`, `test_data_nascimento` e `test_sqlite_persiste`. Situação atual: 13 de 13 requisitos com teste associado.

## Diagrama

```mermaid
flowchart LR
    R[RN03 - CPF sem duplicidade] --> A[ADR-005 - Validação no Service]
    A --> C[PessoaService._validar]
    C --> T[test_cpf_duplicado]
    R -.-> A4[ADR-004 - SQLite com cpf UNIQUE]
    A4 -.-> C2[SqlitePessoaRepository]
```
