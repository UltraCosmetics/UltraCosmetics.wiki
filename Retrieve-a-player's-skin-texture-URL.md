To retrieve a player's current skin texture URL, you can go to `https://sessionserver.mojang.com/session/minecraft/profile/<player's uuid>` with no dashes between. For example, `https://sessionserver.mojang.com/session/minecraft/profile/4566e69fc90748ee8d71d7ba5aa00d20`. This will give you something like this:
```json
{
  "id" : "4566e69fc90748ee8d71d7ba5aa00d20",
  "name" : "Thinkofdeath",
  "properties" : [ {
    "name" : "textures",
    "value" : "ewogICJ0aW...0KICB9Cn0="
  } ],
  "profileActions" : [ ]
}
```

The `value` property should be a really long base64-encoded string. Copy it and paste it into a base64 decoder, such as [this](https://www.base64decode.org/). That should give you a result like this:
```json
{
  "timestamp" : 1699558035484,
  "profileId" : "4566e69fc90748ee8d71d7ba5aa00d20",
  "profileName" : "Thinkofdeath",
  "textures" : {
    "SKIN" : {
      "url" : "http://textures.minecraft.net/texture/74d1e08b0bb7e9f590af27758125bbed1778ac6cef729aedfcb9613e9911ae75"
    },
    "CAPE" : {
      "url" : "http://textures.minecraft.net/texture/b0cc08840700447322d953a02b965f1d65a13a603bf64b17c803c21446fe1635"
    }
  }
}
```

There you have it! Make sure to copy the one under `SKIN` rather than `CAPE` if you're looking for the skull.