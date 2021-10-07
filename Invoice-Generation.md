```cs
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