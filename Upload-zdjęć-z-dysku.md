**Upload zdjęć z dysku**

````c#
var file = File.ReadAllBytes(@"C:\image.png");
var link = await allegroApi.Query(new UploadImageCommand()
{
    Authorization = auth_token,
    File = file
});
````

 [auth_token](https://github.com/PiotrFerenc/Allegro-api-rest-client/wiki/Autoryzacja)