## Chave pública
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "15539CBCCC294038B18DE6ABE7C1217D"
});

var request = new PagBankRequest<object>
{
    Method = Method.Put,
    Endpoint = "public-keys"
};
var response = await client.ExecuteAsync(request);
```

## Consultar chave pública
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "15539CBCCC294038B18DE6ABE7C1217D"
});

var request = new PagBankRequest<object>
{
    Method = Method.Get,
    Endpoint = "public-keys"
};
var response = await client.ExecuteAsync(request);
```
