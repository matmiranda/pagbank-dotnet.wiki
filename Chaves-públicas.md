## Criar chave pública
 ```c#
var body = new PagBankBody
{
    Type = "card",
};

var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Post);
client.WithJsonBody(body);
client.WithToken("your-token");
client.WithResource("public-keys");
var response = await client.ExecuteAsync();
```

## Consultar chave pública
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Get);
client.WithToken("your-token");
client.WithResource("public-keys/card");
var response = await client.ExecuteAsync();
```

## Alterar chave pública
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Put);
client.WithToken("your-token");
client.WithResource("public-keys/card");
var response = await client.ExecuteAsync();
```