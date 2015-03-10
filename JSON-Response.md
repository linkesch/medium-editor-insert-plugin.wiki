The insert plugin is used [jquery-file-upload](https://github.com/blueimp/jQuery-File-Upload/) plugin for uploading images.
After uploading any image to the server, it should send JSON response to the client with URI of uploaded image.

In brief, response from the server after uploading any image should have a minimal structure looks like:

```json
{ 
  files:
    [
      {
        url: "http://url.to/image/"
      }
    ]
}
```

For more detail information, read [wiki](https://github.com/blueimp/jQuery-File-Upload/wiki/JSON-Response) of the jquery-file-upload plugin.

