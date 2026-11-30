# ADR-001: Organizar a aplicação em MVC com camada de serviço

**Status:** Aceita

## Contexto
O sistema recebe requisições HTTP, aplica regras de validação e grava dados. Misturar essas três responsabilidades no mesmo arquivo dificulta a leitura e impede testar as regras sem subir o servidor.

## Decisão
- **Controller** (`src/controllers/pessoa_controller.py`, Blueprint do Flask): trata apenas HTTP (lê o formulário, chama o serviço, redireciona ou renderiza).
- **Service** (`src/services/pessoa_service.py`): concentra as regras de negócio.
- **View** (`src/views/*.html`): templates Jinja2.
- **Model** (`src/models/pessoa.py`): dataclass `Pessoa`.

## Consequências
- (+) As regras de negócio são testadas diretamente no `PessoaService`, sem HTTP.
- (+) Cada requisito aponta para poucos componentes na matriz de rastreabilidade.
- (−) Mais arquivos e camadas para um sistema pequeno.

**Requisitos relacionados:** RF01, RF02, RF04, RF05.
