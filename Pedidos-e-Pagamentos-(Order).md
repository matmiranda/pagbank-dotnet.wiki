## Criar pedido

```c#
var body = new PagBankBody();
body.Customer = new Customer();
body.Shipping = new Shipping();
body.Shipping.Address = new Address();
body.Customer.Name = "Jose da Silva";
body.Customer.Email = "email@test.com";
body.Customer.TaxId = "12345678909";
body.Shipping.Address.Street = "Avenida Brigadeiro Faria Lima";
body.Shipping.Address.Number = "1384";
body.Shipping.Address.Complement = "apto 12";
body.Shipping.Address.Locality = "Pinheiros";
body.Shipping.Address.City = "São Paulo";
body.Shipping.Address.RegionCode = "SP";
body.Shipping.Address.Country = "BRA";
body.Shipping.Address.PostalCode = "01452002";
body.ReferenceId = "ex-00001";
body.Customer.Phones = new List<Phone>

{
    new Phone
    {
        Area = 11,
        Country = 55,
        Number = 999999999,
        Type = "MOBILE"
    }
};
body.Items = new List<Item>
{
    new Item
    {
        Name = "nome do item",
        Quantity = 1,
        UnitAmount = 500
    }
};
body.QrCodes = new List<QrCodes>
{
    new QrCodes
    {
        Amount = new Amount
        {
            Value = 500
        },
        ExpirationDate = new DateTimeOffset(DateTime.Now)
    }
};
body.NotificationUrls = new List<string>
{
    "https://meusite.com/notificacoes"
};

var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Post);
client.WithJsonBody(body);
client.WithToken("your-token");
client.WithResource("orders");
var response = await client.ExecuteAsync();
```

## Consultar pedido
```C#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Get);
client.WithToken("your-token");
client.WithResource("orders/ORDE_XXXXXXXXXXX");
var response = await client.ExecuteAsync();
```