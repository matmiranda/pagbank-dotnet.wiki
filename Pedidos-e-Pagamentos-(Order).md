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
body.Charges = new List<Charge>
{
    new Charge
    {
        Amount = new Amount
        {
            Value = 123,
            Currency = "123"
        },
        PaymentMethod = new PaymentMethod
        {
            Card = new Card
            {
                Holder = new Holder
                {
                    Name = "123"
                },
                TokenData = new TokenData
                {
                    RequestorId = "123",
                    Wallet = "APPLE_PAY",
                    Cryptogram = "123",
                    EcommerceDomain = "123",
                    AssuranceLevel = 123
                }
                ,Id = "123",
                Encrypted = "123",
                Number = "",
                NetworkToken = "123",
                ExpMonth = 1,
                ExpYear = 1,
                SecuritCode = "123",
                Store = true
            },
            AuthenticationMethod = new AuthenticationMethod
            {
                Type = "THREEDS",
                Cavv = "123",
                Eci = "123",
                Xid = "123",
                Version = "123",
                DstransId = "123",
                Id = "123"
            },
            Boleto = new Boleto
            {
                InstructionLines = new InstructionLines
                {
                    Line1 = "",
                    Line2 = ""
                },
                Holder = new Holder
                {
                    Address = new Address
                    {
                        Street = "123",
                        Number = "123",
                        Complement = "123",
                        Locality = "123",
                        City = "123",
                        RegionCode = "123",
                        Country = "123",
                        PostalCode = "123"
                    },
                    Name = "123",
                    TaxId = "123",
                    Email = "123"
                },
                DueDate = "123"
            },
            Type = "DEBIT_CARD",
            Installments = 123,
            Capture = true,
            SoftDescriptor = "123"
        },
        ReferenceId = "ex-00001",
        Description = "123",
        NotificationUrls = "123"
    }
};

//parei aqui

var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Post);
client.WithJsonBody(body);
client.WithToken("your-token");
client.WithResource("orders");
var response = await client.ExecuteAsync();
```