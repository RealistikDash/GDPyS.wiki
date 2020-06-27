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
// 20200627233130
// http://devvgdpys.ussr.pl/api/getlevel/9

{
  "status": 200,
  "id": 9,
  "name": "Gamer",
  "description": "",
  "likes": 2,
  "downloads": 7,
  "customsong": false,
  "songid": 0,
  "audiotrack": 0,
  "uploaded": "1588969814",
  "coins": 3,
  "length": 3,
  "creator": {
    "username": "Phyte",
    "userid": 7,
    "accountid": "7"
  },
  "rate": {
    "difficulty": "demon",
    "stars": 10,
    "magic": false,
    "awarded": false,
    "featured": false,
    "epic": false
  },
  "message": "Success!"
}
```