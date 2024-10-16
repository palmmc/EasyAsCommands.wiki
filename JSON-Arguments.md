# JSON Arguments
For editing and creating commands directly as JSON, you'll have to write everything out manually. Here is the documentation for how new additions should be formatted.


***
## Main JSON Format
> Command data consists of two parts; `commands`, which defines the command properties, and `functions`, which define their execution.
```json
{
    "commands": {},
    "functions": {}
}
```
***
## Command JSON Format
> Each command object is defined by a key, which is the name of the command. The object then contains the command attributes.
> <br>`?` - For more information about command attributes, see the wiki page [Command Attributes](/palmmc/EasyAsCommands/wiki/Command-Attributes).
>
> ### Types:
> `"description"` - `str | string`
> 
> `"usages"` - `list[str] | string[]`
> 
> `"aliases"` - `list[str] | string[]`
> 
> `"permissions"` - `list[str] | string[]`
> <br><br>
```json
"helloworld": {
    "description": "Example command.",
    "usages": ["/helloworld <message: str> <amount: int>"],
    "aliases": ["hello", "hi"],
    "permissions": ["easyas.command.all"],
}
```
***
## Function JSON Format
```
    "item": string,   # Item identifier.
    "title": string,   # Display name for item.
    "price": int,   # Price of item.
    "value": int,   # Sell price of an item.
    "category": string,   # Category identifier.
    "icon": string   # Path to icon image for item.
```
> ### Placeholders
> 
> ### Example
> ```json
> {
>     "item": "minecraft:oak_log",
>     "title": "Oak Log",
>     "price": 10,
>     "value": 0,
>     "category": "blocks",
>     "icon": "textures/blocks/log_oak.png"
> }
> ```
***
`?` = Optional
