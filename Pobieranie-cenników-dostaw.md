
**Pobieranie cenników dostaw**

https://developer.allegro.pl/news/2018-08-14-cenniki_dostawy/#list

```c#
var result = await allegroApi.Query(new GetSellerShippingRatesQuery()
{
    Authorization = authorization,
    SellerId = "123456"
 });
```