
**Wystawianie ofert**
```c#
var auth = "auth-code";
                
var offer = await allegroApi.Query(new OfferByIdQuery()
{
    Authorization = authorization,
    OfferId = "1234567890"
});

Console.WriteLine(offer.Name);
                
var result = await allegroApi.Query(new CreateDraftOfferCommand()
{
    Authorization = authorization,
    Offer = new NewOffer(offer)
});

Console.WriteLine(result); //<-- draft id
```