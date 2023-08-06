## Criptografia
### Chave pública
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "your-token"
});

var request = new PagBankRequest<object>
{
    Method = Method.Put,
    Endpoint = "public-keys"
};
var response = await client.ExecuteAsync(request);
```

### Consultar chave pública
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "your-token"
});

var request = new PagBankRequest<object>
{
    Method = Method.Get,
    Endpoint = "public-keys"
};
var response = await client.ExecuteAsync(request);
```

## Preferências de notificação
### Consultar preferências de notificações
### Alterar preferências de notificações 
