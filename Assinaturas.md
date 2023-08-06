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
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "your-token"
});

var request = new PagBankRequest<object>
{
    Method = Method.Get,
    Endpoint = "preferences/notifications"
};
var response = await client.ExecuteAsync(request);
```
### Alterar preferências de notificações
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "your-token"
});

var body = new
{
    email = new
    {
        merchant = new
        {
            enabled = false
        },
        customer = new
        {
            enabled = false
        }
    }
};

var request = new PagBankRequest<object>
{
    Body = body,
    Method = Method.Put,
    Endpoint = "preferences/notifications"
};
var response = await client.ExecuteAsync(request);
```
