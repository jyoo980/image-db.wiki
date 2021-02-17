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

`GET /images/author/:author`


* `author`: the author for which you want to retrieve images

Returns a list of images that belong to the given author parameter.

Usage: `curl localhost:8080/images/author/john`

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

Returns a list of metadata of the images that belong to the given author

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

Returns the metadata of an image with the given id.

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

# POST Routes

`POST /images/:author/:id`

* `author`: the author to which the image you are uploading belongs.
* `id`: the id of the image you are uploading.

Creates a record of an image with a given author and id in the database.

Usage: `curl -F "image=../fun-meme.png" localhost:8080/images/yoo/some-image`

Response
```json
{
  "results" : "some-image"
}
```

# DELETE Routes

`DELETE /images/:author/:id`

* `author`: the author to which the image you are deleting belongs.
* `id`: the id of the image you are deleting.

Deletes the image with the given author and id from the database.

Usage: `curl -X DELETE localhost:8080/images/yoo/some-image`

Response
```json
{
  "results" : 1
}
```

`DELETE /image/author/:author`

* `author`: the author to which the images you are deleting belong.

Bulk-deletes images that belong to the given author.

Usage: `curl -X DELETE localhost:8080/images/author/yoo`

Response
```json
{
  "results" : 10
}
```

