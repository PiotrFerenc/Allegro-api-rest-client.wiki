**Pobieranie szczegółów oferty:**

https://developer.allegro.pl/documentation/#operation/getOfferUsingGET

```C#
var result = await allegroApi.Query(new GetOfferByIdQuery()
{
    OfferId = "10862116958",
    Authorization = authorization
});                
```
