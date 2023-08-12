## Criar certificado digital

```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Post);
client.WithToken("your-token");
client.AddOrUpdateHeader("X_CHALLENGE", "your-decrypted");
client.WithResource("certificates");
var response = await client.ExecuteAsync();
```