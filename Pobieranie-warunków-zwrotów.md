**Warunki zwrotów**

https://developer.allegro.pl/news/2017-04-05-news_warunki_oferty/

```c#
var result = await allegroApi.Query(new GetReturnPoliciesQuery()
{
    Authorization = authorization,
    SellerId = "123456"
});