# GDPyS API
## What is it?
The aim of this API is to make the development of apps such as Discord bots and frontends and easier task. Rather than pretending to be a Geometry Dash client and working with the annoying responses GD uses, you are provided with a nice, restful, JSON API.

## Routes
All routes begin with `/api` to differentiate them from everything else.

`/api/getlevel/<LevelID>` - Returns information for a level with a given level ID.

### GetLevel

The level information route is accessed with a GET request. Replace the `<LevelID>` with the ID of the level you want data for. In the end, your link should look something like this: http://devvgdpys.ussr.pl/api/getlevel/9 . Since this is a simple GET request, you can simply view it from your browser.

The response will looks similar to this:
```
// 20200721234040
// http://devvgdpys.ussr.pl/api/getlevel/22

{
  "status": 200,
  "id": 22,
  "name": "Reuploaded Level 2",
  "description": "",
  "likes": 0,
  "downloads": 4,
  "customsong": true,
  "songid": 931349,
  "audiotrack": 0,
  "uploaded": "1595098223",
  "coins": 0,
  "length": 0,
  "creator": {
    "username": "RealistikDash",
    "userid": 4,
    "accountid": "4"
  },
  "rate": {
    "difficulty": "demon",
    "stars": 10,
    "magic": false,
    "awarded": false,
    "featured": false,
    "epic": false
  },
  "comments": [
    {
      "userID": 1,
      "username": "RealistikDash",
      "comment": "ok",
      "timestamp": 1595273372,
      "likes": 0,
      "percent": 32
    },
    {
      "userID": 1,
      "username": "RealistikDash",
      "comment": "pa po pe",
      "timestamp": 1595366985,
      "likes": 0,
      "percent": 0
    }
  ],
  "message": "Success!"
}
```

This response contains basic level stats such as likes, creator info and upload date alongside all the comments.