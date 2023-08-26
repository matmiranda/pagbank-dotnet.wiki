## Criar pedido

```c#
var body = new PagBankBody();
var phone = new Phone();
var item = new Item();
var qrCode = new QrCodes();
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
body.Customer.Phones = new List<Phone>();
phone.Area = 11;
phone.Country = 55;
phone.Number = 999999999;
phone.Type = "MOBILE";
body.Customer.Phones.Add(phone);
body.Items = new List<Item>();
item.Name = "nome do item";
item.Quantity = 1;
item.UnitAmount = 50;
body.Items.Add(item);
body.QrCodes = new List<QrCodes>();
qrCode.Amount = new Amount { Value = 500 };
qrCode.ExpirationDate = new DateTimeOffset(DateTime.Now);
body.QrCodes.Add(qrCode);
body.NotificationUrls = new List<string> { "https://meusite.com/notificacoes" };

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

## Consultar pedido através de parâmetros
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Get);
client.WithToken("your-token");
client.WithResource("orders?charge_id=CHAR_XXXXXXXXXXXXX");
var response = await client.ExecuteAsync();
```

## Pagar pedido
```c#
trabalhando...
```