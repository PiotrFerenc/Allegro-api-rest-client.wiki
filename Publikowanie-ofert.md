
**Publikowanie ofert**

```c#
var result = await allegroApi.Query(new PublishOffersCommand()
{
    Authorization = authorization,
    Offers = new List<OfferId>()
    {
        new OfferId("11124109817")
    }
});
```
