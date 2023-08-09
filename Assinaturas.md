## Criptografia
### Chave pública
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.SandboxSignature);
client.WithMethod(PagBankMethod.Put);
client.WithToken("your-token");
client.WithResource("public-keys");
var response = await client.ExecuteAsync();
```

### Consultar chave pública
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.SandboxSignature);
client.WithMethod(PagBankMethod.Get);
client.WithToken("your-token");
client.WithResource("public-keys");
var response = await client.ExecuteAsync();
```

## Preferências de notificação
### Consultar preferências de notificações
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.SandboxSignature);
client.WithMethod(PagBankMethod.Get);
client.WithToken("your-token");
client.WithResource("preferences/notifications");
var response = await client.ExecuteAsync();
```
### Alterar preferências de notificações
```c#
var body = new PagBankBody
{
    Email = new Email
    {
        Merchant = new Merchant { Enabled = true },
        Customer = new Customer { Enabled = false }
    }
};
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.SandboxSignature);
client.WithMethod(PagBankMethod.Put);
client.WithToken("your-token");
client.WithJsonBody(body);
client.WithResource("preferences/notifications");
var response = await client.ExecuteAsync();
```

## Planos
### Criar plano
```c#
var body = new PagBankBody
{
    Amount = new Amount { Currency = "BRL", Value = 150099 },
    Interval = new Interval { Unit = "MONTH", Length = 1 },
    Trial = new Trial { Enabled = true, HoldSetupFee = false },
    PaymentMethod = new List<string> { "CREDIT_CARD" },
    Name = "meu plano 1",
    Description = "descrição do meu plano",
    SetupFee = 10
};
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.SandboxSignature);
client.WithMethod(PagBankMethod.Post);
client.WithToken("your-token");
client.WithJsonBody(body);
client.WithResource("plans");
var response = await client.ExecuteAsync();
```

### Consultar por id
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.SandboxSignature);
client.WithMethod(PagBankMethod.Get);
client.WithToken("your-token");
client.WithResource("plans/PLAN_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX");
var response = await client.ExecuteAsync();
```

### Listar planos
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.SandboxSignature);
client.WithMethod(PagBankMethod.Get);
client.WithToken("your-token");
client.WithResource("plans?offset=0&limit=100");
var response = await client.ExecuteAsync();
```

### Alterar plano
```c#
var body = new PagBankBody
{
    Amount = new Amount { Currency = "BRL", Value = 150099 }
};
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.SandboxSignature);
client.WithMethod(PagBankMethod.Put);
client.WithJsonBody(body);
client.WithToken("your-token");
client.WithResource("plans/PLAN_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX");
var response = await client.ExecuteAsync();
```

### Ativar plano

```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.SandboxSignature);
client.WithMethod(PagBankMethod.Put);
client.WithToken("your-token");
client.WithResource("plans/PLAN_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX/activate");
var response = await client.ExecuteAsync();
```

### Inativar plano

```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.SandboxSignature);
client.WithMethod(PagBankMethod.Put);
client.WithToken("your-token");
client.WithResource("plans/PLAN_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX/inactivate");
var response = await client.ExecuteAsync();
```
