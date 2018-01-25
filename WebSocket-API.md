# Globals

The following Javascript globals variables are provided to widget pages:

`qWidgetName` - Contains the defined name of this widget

`qWsServerUrl` - Contains the URL to connect to the local WebSocket server

### Sample Usage

```javascript
websocket = new WebSocket(qWsServerUrl);
```

# App Launcher

### Message Format

```json

{
    "widget": qWidgetName,
    "type": "launcher",
    "app": "<appcmd>"
}
```

### Sample Code

Assuming `websocket` is connected:

```javascript

var msg = {};
msg["widget"] = qWidgetName;
msg["type"] = "launcher";

function launch(app)
{
    msg["app"] = app;

    websocket.send(JSON.stringify(msg));
}
```

Where `app` is a registered command in Quasar settings.

# Data Messaging

## Client to Server

### Message Format

```json

{
    "widget": qWidgetName,
    "type": "<type>",
    "plugin": "<pluginCode>",
    "source": "<dataSrc>"
}

```

### Field Descriptions

`widget` - This widget's defined name. Use the global parameter `qWidgetName`

`type` - Currently supported values: `subscribe`, `poll`

`plugin` - Target plugin's codename

`source` - (For `subscribe` type) Comma delimited list of data source codenames to subscribe to. (For `poll` type) A single data source codename to poll data from.

### Sample Usage

```javascript

function subscribe() {
    var reg = {};

    reg["widget"] = qWidgetName;
    reg["type"] = "subscribe";
    reg["plugin"] = "win_simple_perf";
    reg["source"] = "cpu,ram";

    websocket.send(JSON.stringify(reg));
}

```


## Server to Client

### Data Payload

```json

{
    "type": "data",
    "plugin": "<pluginCode>",
    "source": "<dataSrc>",
    "data": "<data from plugin source>"
}

```

### Field Descriptions

`type` - Currently supported values: `data`, `settings`

`plugin` - Plugin codename

`source` - Data source codename

`data` - The payload. The client is responsible for parsing this. Must be a valid JSON supported type. If the `type` is `settings`, then this field contains a JSON object which contains name-value pairs of the plugin's configuration.

### Sample Usage
From the sample widget `simple_perf`

```javascript

function parseMsg(msg) {
    var data = JSON.parse(msg);

    switch (data["type"]) {
        case "data":
            processData(data);
            break;
        default:
            console.log("Unsupported message type " + data["type"]);
            break;
    }
}

function processData(data) {
    if (data["plugin"] == "win_simple_perf") {
        var val = data["data"];

        switch (data["source"]) {
            case "cpu":
                $('span#cpu_val').text(val);
                break;
            case "ram":
                var pct = Math.round((val["used"] / val["total"]) * 100);
                $('span#ram_val').text(pct);
                break;
            default:
                console.log("Unknown source type " + data["source"]);
                break;
        }
    }
}
```