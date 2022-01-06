**Aktualizacja oferty**
```c#
var auth = "auth-code";

var offer = await allegroApi.Query(new OfferByIdQuery()
{
    Authorization = authorization,
    OfferId = "1234567890"
});

var result = await allegroApi.Query(new UpdateOfferCommand()
{
    Authorization = authorization,
    Offer = offer
});