# Cadastro de Produtos – API REST (ASP.NET Core / .NET 8)

CRUD de produtos (Codigo, Nome, Valor) com armazenamento em memória.

## Estrutura
```
CadastroProdutos/            API
  Models/Produto.cs          dados + validações (DataAnnotations)
  Services/IProdutoService.cs   contrato
  Services/ProdutoService.cs    regras de negócio (em memória, thread-safe)
  Controllers/ProdutosController.cs   rotas HTTP
  Middleware/GlobalExceptionHandler.cs   erro 500 padronizado
  Program.cs                 configuração e injeção de dependência
CadastroProdutos.Tests/      testes xUnit (unitários + integração)
docs/                       relatório (PDF e Markdown)
```

## Como executar
Pré-requisito: .NET SDK 8.0.
```bash
cd CadastroProdutos
dotnet run            # http://localhost:5085
```
## Como testar
```bash
dotnet test                         # na raiz; precisa de internet na 1ª vez (restaura pacotes NuGet)
```

## Endpoints
| Operação | Método | Rota | Sucesso |
|---|---|---|---|
| Cadastrar | POST | /api/produtos | 201 |
| Listar | GET | /api/produtos | 200 |
| Buscar por nome | GET | /api/produtos?nome=tecla | 200 |
| Consultar | GET | /api/produtos/{codigo} | 200 / 404 |
| Atualizar | PUT | /api/produtos/{codigo} | 204 / 400 / 404 |
| Excluir | DELETE | /api/produtos/{codigo} | 204 / 404 |

Exemplo (Postman, POST http://localhost:5085/api/produtos):
```json
{ "codigo": 1, "nome": "Teclado", "valor": 150.00 }
```
Erros seguem o padrão ProblemDetails (RFC 7807): 400 validação, 404 não encontrado, 409 código duplicado, 500 erro interno.
