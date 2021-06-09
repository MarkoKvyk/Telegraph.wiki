You can upload files to Telegraph, to use it in the future. 

You can upload files up to `5MB`, with extentions: `.jpg`, `.jpeg`, `.png`, `.gif`, `.mp4`.

1. [FileToUpload model](#filetoupload-model)
2. [Upload file](#upload-file)
3. [Upload files](#upload-files)

## FileToUpload model

```C#
public class FileToUpload
{
    /// <summary>
    /// File bytes
    /// </summary>
    public byte[] Bytes { get; set; }

    /// <summary>
    /// MIME type. Available: image/gif, image/jpeg, image/jpg, image/png, video/mp4
    /// </summary>
    public string Type { get; set; }
}
```

## Upload file

```C#
var client = new TelegraphClient();

var file = new FileToUpload
{
    Bytes = File.ReadAllBytes("Telegraph_logo.png"),
    Type = "image/png"
};

var uploadedFile = await client.UploadFile(file);
```
To get file path on Telegraph: `uploadedFile.Path`;

To get file link: `uploadedFile.Link`;


## Upload files
The same as [Upload file](#upload-file), but with `IEnumarable<FileToUpload>`:
```C#
var client = new TelegraphClient();

var files = new List<FileToUpload>()
{
    new FileToUpload
    {
        Bytes = File.ReadAllBytes("ExampleImage.png"),
        Type = "image/png"
    },
    new FileToUpload
    {
        Bytes = File.ReadAllBytes("SimpleImage.png"),
        Type = "image/png"
    },
};

var files = await client.UploadFiles(files);
```

And as result you will get the `List` of uploaded files.