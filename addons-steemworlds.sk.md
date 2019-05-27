Steemworlds.sk is a addon to STEEM.CRAFT which allows you to load and save worlds to the Steem Blockchain using a public Steem node without any third party service.

### Usage




### Advanced details

#### Comment storage
Comments created by the addon can be modified in the options. But the json metadata of the comments should always look similar to this:
```
{"app":"STEEM.CRAFT","format":"markdown","world":[{"x":-1,"z":-1,"i":1,"b":"33160294"},{"x":-1,"z":0,"i":1,"b":"33160303"},{"x":-1,"z":-1,"i":2,"b":"33160301"},{"x":0,"z":-1,"i":1,"b":"33160314"},{"x":-1,"z":0,"i":2,"b":"33160308"},{"x":0,"z":0,"i":1,"b":"33160322"},{"x":0,"z":-1,"i":2,"b":"33160316"},{"x":0,"z":0,"i":2,"b":"33160324"}]}
```

It contains the following data:

|app|format|world|
|-|-|-|
|STEEM.CRAFT|markdown| [{"x":`chunk x-coordinate`,"z":`chunk z-coordiate`,"i":`chunk part id`,"b":"`blockid`"}] (this part is compressed and base64 encoded) |
|||H4sIAAAAAAAAAHXPsQmAUAyE4VXts8FrDuycRCwcQXAER8klyHt2CmIRjVWaj5/LvGJE6SiY7jOgmKBHgbtVq3pgkwQxoPZC+g3RUhM65GP0dxBbamJnjyaZY8xIqJhmxAO5nlpOdrSklEQBAAA=|

The `world` data can increase the more and bigger chunks the world has. Due to limitations, the json metadata can't be unlimited in size, this is going to limit the size of the world. Referencing all blocks is limit to a maximum of  around 16kb. This is why the referencing data is compressed and stored as base64.

#### Custom JSON transactions
The chunks are not directly stored in the comments, the comments just store a reference to each custom JSON transaction. This allows also bigger worlds to be saved.