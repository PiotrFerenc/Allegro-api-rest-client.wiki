**Dziennik zdarzeń w ofertach sprzedawcy:**

https://developer.allegro.pl/documentation/#operation/getOfferEvents

```C#
var result = await allegroApi.Query(new GetOfferEventsQuery()
{
    Type = GetOfferEventsQuery.OfferEventType.OFFER_ACTIVATED,
    Authorization = authorization,
    Limit = 1000,
    From = "ID-EVENTU"
});
```