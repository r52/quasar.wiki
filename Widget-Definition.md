A widget definition is a JSON file that contains at least the following parameters:

`name`: name of the widget

`width`: width of the widget

`height`: height of the widget

`startFile`: entry URL for the widget

`transparentBg`: whether the widget background is transparent

### Example ###

```json

{
    "name": "simple_perf",
    "width": 400,
    "height": 120,
    "startFile": "index.html",
    "transparentBg": true,
    "required": ["win_simple_perf"]
}
```

## Optional Parameters ##

`required` - `string array`: A string array containing plugin codes that the widget requires to function. The widget will fail to load if one or more of the plugins defined here are unavailable.

`remoteAccess` - `true/false`: By default, the Chrome instances hosting locally defined widgets cannot access remote URLs (i.e. over ajax) due to Cross-Origin restrictions. This parameter can be defined by a widget to allow remote URL accesses. If the parameter is defined, a security warning will be shown when loading the widget to remind that the widget should be from a trusted source when allowing remote URL access.

`clickable` - `true/false`: Defines whether the widget's contents can be interacted with (e.g. links etc.)