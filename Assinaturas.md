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

## Planos
### Criar plano
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "your-token"
});

var body = new
{
    amount = new
    {
        currency = "BRL",
        value = 150099
    },
    interval = new
    {
        unit = "MONTH",
        length = 1
    },
    trial = new
    {
        enabled = false,
        hold_setup_fee = false
    },
    payment_method = new[] { "CREDIT_CARD" },
    name = "meu plano 1",
    description = "descrição do meu plano",
    setup_fee = 10
};

var request = new PagBankRequest<object>
{
    Body = body,
    Method = Method.Post,
    Endpoint = "plans"
};
var response = await client.ExecuteAsync(request);
```

### Consultar por id
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "your-token"
});

var request = new PagBankRequest<object>
{
    Method = Method.Get,
    Endpoint = "plans/PLAN_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
};
var response = await client.ExecuteAsync(request);
```

### Listar planos
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "your-token"
});

var request = new PagBankRequest<object>
{
    Method = Method.Get,
    Endpoint = "plans?offset=0&limit=100"
};
var response = await client.ExecuteAsync(request);
```

### Alterar plano
```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "your-token"
});

var body = new
{
    amount = new
    {
        currency = "BRL",
        value = 180099
    }
};

var request = new PagBankRequest<object>
{
    Body = body,
    Method = Method.Put,
    Endpoint = "plans/PLAN_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
};
var response = await client.ExecuteAsync(request);
```

### Ativar plano

```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "your-token"
});

var request = new PagBankRequest<object>
{
    Method = Method.Put,
    Endpoint = "plans/PLAN_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX/activate"
};
var response = await client.ExecuteAsync(request);
```

### Inativar plano

```c#
var client = new PagBankClient(new PagBankConfig
{
    BaseUrl = BaseUrl.SandboxSignature,
    Token = "your-token"
});

var request = new PagBankRequest<object>
{
    Method = Method.Put,
    Endpoint = "plans/PLAN_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX/inactivate"
};
var response = await client.ExecuteAsync(request);
```
