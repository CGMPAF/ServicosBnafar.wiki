1. Token inválido (401)
```ruby
{
    "error": "invalid_token",
    "error_description": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOiIwNTYwMzU5NDk3NyIsImF1dGhvcml0aWVzIjpbIlJPTEVfV1MtQk5EQUZfVVNVV1MiLCJST0xFX1dTLUJOREFGIl0sImp0aSI6ImNjYTRkYjhhLTBlMjAtNGFjYi1iMjc5LTlmYzg0YmQxYzIyMCIsImNsaWVudF9pZCI6IkhPUlVTV1NCIiwic2NvcGUiOlsiQ05TRElHSVRBTCIsIkdPVkJSIiwiU0NQQSJdLCJvcmdhbml6YXRpb24iOiJEQVRBU1VTIn0.rprMBgUyuzM3gZ1Wn_dsbkhji_apzanW_BMkDKoQ4jE."
}
```

2. Token ausente (403)
```ruby
{
    "timestamp": "2020-04-01T18:58:41Z",
    "status": 403,
    "error": "Forbidden",
    "message": "Access Denied",
    "path": "/bnafar/produto/ibge/23/entrada/"
}
```

3. Violação do contrato (400)
```ruby
{
    "http-status": 400,
    "recurso-api": "POST:/bnafar/produto/ibge/41/entrada/",
    "erro-causa": "MethodArgumentNotValidException",
    "erro-mensagem": "Validator",
    "mensagem-negocio": "Validações gerais de campos",
    "exceptions": [
        {
            "codigo": "NotNull",
            "mensagem": "Não deve ser nulo",
            "caminho": "itens[0].dataValidade"
        },
        {
            "codigo": "NotBlank",
            "mensagem": "Não deve estar em branco",
            "caminho": "itens[0].lote"
        }
    ]
}
```

4. Violação de regra negocial (422)
```ruby
{
    "http-status": 422,
    "recurso-api": "POST:/bnafar/produto/ibge/41/entrada/",
    "erro-causa": "NegocioException",
    "erro-mensagem": "Business",
    "mensagem-negocio": "A solicitação não atende aos requisitos negociais definidos",
    "exceptions": [
        {
            "codigo": "MSG07",
            "mensagem": "O CNES não está cadastrado no Código IBGE informado."
        }
    ]
} 
```

5. Perfil não autorizado para o município ou estado (401) 
```ruby
{
    "timestamp": "2020-04-02T14:47:38Z",
    "status": 401,
    "error": "Unauthorized",
    "message": "MSG02 - O usuário autenticado não pode executar requisições para o Código IBGE 11.",
    "path": "/bnafar/produto/ibge/11/saida/"
}
```

6. Ausência de parâmetro (id) na URL (405) 
```ruby
{
    "http-status": 405,
    "recurso-api": "DELETE:/bnafar/produto/ibge/11/dispensacao/",
    "erro-causa": "HttpRequestMethodNotSupportedException",
    "erro-mensagem": "",
    "mensagem-negocio": "",
    "exceptions": [
        {
            "mensagem": "Request method 'DELETE' not supported"
        }
    ]
}
```
6. Erro interno do serviço (500) 
```ruby
{
    "http-status": 500,
    "recurso-api": "POST:/bnafar/produto/ibge/53/posicao-estoque/",
    "erro-causa": "InfraException",
    "erro-mensagem": "Infraestrutura",
    "mensagem-negocio": "Ocorreu um erro inesperado",
    "exceptions": [
        {
            "codigo": "MSG44",
            "mensagem": "O Serviço http://servicosinternosdev.saude.gov está indisponível."
        }
    ]
}
```
```ruby
{
    "timestamp": "2020-04-16T17:42:00Z",
    "status": 500,
    "error": "Internal Server Error",
    "message": "Transaction was rolled back in a different thread!; nested exception is org.hibernate.HibernateException: Transaction was rolled back in a different thread!",
    "path": "/bnafar/produto/ibge/53/dispensacao/"
}
```
