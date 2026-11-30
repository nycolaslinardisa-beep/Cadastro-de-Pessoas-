# ADR-005: Validar regras de negócio no Service com ValidacaoError

**Status:** Aceita

## Contexto
As regras de cadastro (nome, CPF, e-mail, telefone, data) precisam valer para qualquer interface que use o sistema, e o usuário deve ver todos os erros de uma vez.

## Decisão
- `PessoaService._montar` normaliza os dados (remove máscara do CPF e do telefone, e-mail em minúsculas).
- `PessoaService._validar` acumula os erros em um dicionário `{campo: mensagem}` e lança `ValidacaoError`.
- O controller captura a exceção e exibe o formulário com as mensagens ao lado de cada campo.

## Consequências
- (+) Regras em um único lugar, testáveis sem HTTP.
- (+) Todos os erros aparecem juntos.
- (−) A validação ocorre só no servidor; o navegador não valida antes do envio.

**Requisitos relacionados:** RF01, RF04, RN01 a RN06.
