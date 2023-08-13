## Criar aplicação
```c#
var body = new PagBankBody();
body.Name = "teste";
body.Description = "teste";
body.Site = "https://your-site.com.br";
body.RedirectUri = "https://your-redirect.com.br";
body.Logo = "https://your-image.svg";


var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Post);
client.WithJsonBody(body);
client.WithToken("your-token");
client.WithResource("oauth2/application");
var response = await client.ExecuteAsync();
```

## Consultar aplicação
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Get);
client.WithToken("your-token");
client.WithResource("oauth2/application/your-client-id");
var response = await client.ExecuteAsync();
```