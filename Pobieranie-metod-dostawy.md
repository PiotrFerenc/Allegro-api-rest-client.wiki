** Pobieranie metod dostawy ** 

https://developer.allegro.pl/documentation/#operation/getListOfDeliveryMethodsUsingGET
```C#
var result = await allegroApi.Query(new GetDeliveryMethodsQuery()
{
    Authorization = authorization,
});
```