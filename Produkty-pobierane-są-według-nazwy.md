
**Pobieranie produktów**

*Produkty pobierane są według nazwy. Dodatkowo wybierany jest najpodobniejszy za pomocą algorytmu Levenshtein distance. *

```c#
var products = await allegroApi.Query(new GetProductsByNameQuery()
{
    Authorization = authorization,
    Name = "Łożysko stożkowe ZVL 32315A"
});

Console.WriteLine("Łożysko stożkowe ZVL 32315A" );
Console.WriteLine(products.bestProductByName.Name);
```

````text
Łożysko stożkowe ZVL 32315A
ŁOŻYSKO STOŻKOWE ZVL 32315 A 75x160x58
````
