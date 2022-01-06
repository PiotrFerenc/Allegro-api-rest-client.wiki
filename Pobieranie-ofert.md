**Pobieranie ofert**

https://developer.allegro.pl/documentation/#operation/searchOffersUsingGET

```C#
var result = await allegroApi.Query(new GetAllOffersQuery()  
{  
    Authorization = authorization,  
    PublicationStatus = PublicationStatus.Active  
});
```

```c#
    public enum PublicationStatus
    {
        Inactive,
        Active,
        Activating,
        Ended
    }
```