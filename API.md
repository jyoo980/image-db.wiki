# GET Routes

`GET /`

Returns the names of all images added to the database so far.

Usage: `curl localhost:8080/`

Response
```json
{
  "results": [
    "banff.png",
    "victoria.png",
    "grand-canyon.jpeg"
  ]
}
```

`GET /images/:author`


* `author`: the author for which you want to retrieve images

Returns a list of images that belong to the given `:author` parameter.

Usage: `curl localhost:8080/images/john`

Response
```json
{
  "results": [
    "john-birthday.png",
    "screenshot2.png",
  ]
}
```

`GET /images/metadata/author/:author`

* `author`: the author for which you want to retrieve all image metadata for.

Returns a list of metadata of the images that belong to the given `author`

Usage: `curl localhost:8080/images/metadata/author/yoo`

Response
```json
{
  "results" : [
    {
      "name" : "tenet.jpg",
      "author" : "yoo",
      "size" : 156909,
      "ext" : "jpeg",
      "location" : "./tenet.jpg"
    },
    {
      "name" : "meme.jpg",
      "author" : "yoo",
      "size" : 89607,
      "ext" : "jpeg",
      "location" : "./meme.jpg"
    },
    {
      "name" : "mystery-image.gif",
      "author" : "yoo",
      "size" : 90945,
      "ext" : "gif",
      "location" : "./mystery-image.gif"
    }
  ]
}
```





`GET /images/metadata/:id`

* `id`: the image for you you want to retrieve metadata.

Usage: `curl localhost:8080/images/metadata/mystery-image.gif`

Response
```json
{
  "results" : {
    "name" : "mystery-image.gif",
    "author" : "yoo",
    "size" : 90945,
    "ext" : "gif",
    "location" : "./mystery-image.gif"
  }
}
```