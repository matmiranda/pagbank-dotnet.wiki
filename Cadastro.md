## Criar conta
```c#
var body = new PagBankBody();
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Post);
client.WithJsonBody(body);
client.WithToken("your-token");
client.WithClientId("your-client-id");
client.WithClientSecret("your-client-secret");
client.WithResource("accounts");
var response = await client.ExecuteAsync();
```

## Consultar conta
```c#

```