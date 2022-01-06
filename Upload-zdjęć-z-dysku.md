**Upload zdjęć z dysku**

````c#
var file = File.ReadAllBytes(@"C:\image.png");
var link = await allegroApi.Query(new UploadImageCommand()
{
    Authorization = authorization,
    File = file
});
````