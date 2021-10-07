### CODE SNIPPET FOR INVOICE CREATION
```cs
 var createInvoiceModel = new CreateInvoiceModel
            {
                RevenueHeadId = 16,
                TaxEntityInvoice = new TaxEntityInvoice
                {
                    TaxEntity = new TaxEntity
                    {
                        Recipient = "Tax Payer",
                        Email = "taxpayer@example.com",
                        Address = "API local",
                        PhoneNumber = "0804832361",
                        TaxPayerIdentificationNumber = "7777711",
                        RCNumber = null,
                        PayerId = null
                    },
                    Amount = 8903,
                    InvoiceDescription = "Invoice Description here",
                    CategoryId = 1
                },
                ExternalRefNumber = null,
                RequestReference = "Unique ref per request, must be deterministic",
                CallBackURL = "add a call back URL if payment notification is required"
            };
            UriBuilder uri = new UriBuilder("https://URL/api/v1/invoice/create");
            using (var client = new HttpClient())
            {
                HttpRequestMessage request = new HttpRequestMessage(HttpMethod.Post, uri.ToString());
                request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
                request.Content = new StringContent(JsonConvert.SerializeObject(createInvoiceModel), Encoding.UTF8, "application/json");

                var response = await client.SendAsync(request);
                string responseContent = await response.Content.ReadAsStringAsync();

            }
```