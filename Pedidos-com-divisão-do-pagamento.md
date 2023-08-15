## Criar um pedido com divisão do pagamento
```c#
var body = new PagBankBody();
var customer = new Customer();
var phones = new List<Phone>();
var item = new Item();
var items = new List<Item>();
var phone = new Phone();
var charge = new Charge();
var address = new Address();
var charges = new List<Charge>();
var paymentMethod = new PaymentMethod();
var card = new Card();
var holder = new Holder();

body.ReferenceId = "referencia do pedido";
customer.Name = "Jose da Silva";
customer.Email = "email@test.com";
customer.TaxId = "12345678909";
phone.Area = 11;
phone.Number = 999999999;
phone.Type = "MOBILE";
customer.Phone = phone;
item.ReferenceId = "referencia do item";
item.Name = "nome do item";
item.Quantity = 1;
item.UnitAmount = 10000;
charge.ReferenceId = "referencia do pagamento";
charge.Description = "descricao do pagamento";
charge.Amount = new Amount { Value = 10000, Currency = "BRL" };
paymentMethod.Type = "CREDIT_CARD";
paymentMethod.Installments = 1;
card.Number = "4111111111111111";
card.ExpMonth = "12";
card.ExpYear = "2026";
card.SecuritCode = "123";
holder.Name = "Jose da Silva";
card.Holder = holder;
paymentMethod.Card = card;
paymentMethod.Capture = true;
charge.PaymentMethod = paymentMethod;
items.Add(item);
charges.Add(charge);
address.Street = "Avenida Brigadeiro Faria Lima";
address.Number = "1384";
address.Complement = "apto 12";
address.Locality = "Pinheiros";
address.City = "São Paulo";
address.RegionCode = "SP";
address.Country = "BRA";
address.PostalCode = "01452002";
customer.Phones = phones;
body.Customer = customer;
body.Items = items;
body.Charges = charges;
body.Shipping = new Shipping { Address = address };
body.NotificationUrls = new List<string> { "https://meusite.com/notificacoes" };
body.Charges = charges;

var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Post);
client.WithJsonBody(body);
client.WithToken("your-token");
client.WithResource("orders");
var response = await client.ExecuteAsync();
```

## Consultar um pedido com divisão do pagamento
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Get);
client.WithToken("your-token");
client.WithResource("orders/ORDE_XXXXXXXXXXXX");
var response = await client.ExecuteAsync();
```

## Consultar dados da divisão do pagamento
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Get);
client.WithToken("your-token");
client.WithResource("splits/your-split-id");
var response = await client.ExecuteAsync();
```

## Cancelar um pedido com divisão do pagamento
```c#
var client = new PagBankClient();
client.WithBaseUrl(BaseUrl.Sandbox);
client.WithMethod(PagBankMethod.Post);
client.WithToken("your-token");
client.WithResource("charges/CHAR_XXXXXXXXX/cancel");
var response = await client.ExecuteAsync();
```