**Warunki reklamacji**

https://developer.allegro.pl/documentation/#operation/getPublicSellerListingUsingGET

```c#
var result = await allegroApi.Query(new GetImpliedWarrantiesQuery()
{
    Authorization = authorization,
    SellerId = "123456"
});
```