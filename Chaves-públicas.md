## Criar chave pública
 ```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.Sandbox,
    Token = "your-token"
});

var request = new PagBankRequest<object>
{
    Body = new { type = "card" },
    Method = Method.Post,
    Endpoint = "public-keys"
};
var response = await client.ExecuteAsync(request);
```

## Consultar chave pública
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.Sandbox,
    Token = "your-token"
});

var request = new PagBankRequest<object>
{
    Method = Method.Get,
    Endpoint = "public-keys/card"
};
var response = await client.ExecuteAsync(request);
```

## Alterar chave pública
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.Sandbox,
    Token = "your-token"
});

var request = new PagBankRequest<object>
{
    Method = Method.Put,
    Endpoint = "public-keys/card"
};
var response = await client.ExecuteAsync(request);
```