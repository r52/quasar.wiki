# Quick Start #

**See `plugin-api/plugin_types.h` and the sample plugin `win_simple_perf` for more details**

Plugins should include `plugin-api/plugin_api.h` (which includes `plugin-api/plugin_types.h`). Optionally include `plugin-api/plugin_support.h` for further support.

At minimum, a data provider needs to implement 3 functions in additional to `quasar_plugin_load()`

These are:

* `init(quasar_plugin_handle handle)`

* `shutdown(quasar_plugin_handle handle)`

* `get_data(size_t srcUid, quasar_data_handle dataHandle)`

Within the `quasar_plugin_info_t` structure.

For each data source provided by the plugin, a `quasar_data_source_t` entry needs to be created that contains the data source's code name and refresh rate in milliseconds. `quasar_data_source_t::uid` should be initialized to `0`.

The entries should be propagated in `quasar_plugin_info_t::numDataSources` and `quasar_plugin_info_t::dataSources`.

Static data fields should be filled in with the plugin's basic information.

### Example ###

From the sample plugin `win_simple_perf`

```c++

quasar_data_source_t sources[2] =
    {
      { "cpu", 5000, 0 },
      { "ram", 5000, 0 }
    };

...

quasar_plugin_info_t info =
    {
      "Simple Performance Query",
      "win_simple_perf",
      "v1",
      "me",
      "Sample plugin that queries basic performance numbers",

      _countof(sources),
      sources,

      simple_perf_init,
      simple_perf_shutdown,
      simple_perf_get_data,
      nullptr,
      nullptr
    };
```

## quasar_plugin_load() ##

This function should return a pointer to a populated `quasar_plugin_info_t` structure.

Following previous examples:

```c++

quasar_plugin_info_t* quasar_plugin_load(void)
{
    return &info;
}
```

## init ##

If plugin load was successful, each data source entry's `quasar_data_source_t::uid` is filled with a unique identifier. These are used in the `get_data` call to identify the data source being requested. It is up to the plugin to remember these during `init` as they will be referred to by future `get_data` calls.

This function should also allocate or initialize any other resources needed.

From the sample plugin `win_simple_perf`:

```c++

bool simple_perf_init(quasar_plugin_handle handle)
{
    // Process uid entries.
    if (sources[PERF_SRC_CPU].uid != 0)
    {
        calltable[sources[PERF_SRC_CPU].uid] = getCPUData;
    }

    if (sources[PERF_SRC_RAM].uid != 0)
    {
        calltable[sources[PERF_SRC_RAM].uid] = getRAMData;
    }

    return true;
}
```

## shutdown ##

This function should clean up any resources allocated in `init`, including any threads spawned.

## get_data ##

This function is responsible for retrieving the data requested by `srcUid` and populating it into the `quasar_data_handle` handle using functions from `plugin_support.h`.


```c++

bool getCPUData(quasar_data_handle hData)
{
    double cpu = GetCPULoad() * 100.0;

    quasar_set_data_string(hData, std::to_string((int) cpu).c_str());

    return true;
}

bool simple_perf_get_data(size_t srcUid, quasar_data_handle hData)
{
    if (calltable.count(srcUid) == 0)
    {
        warn("Unknown source %Iu", srcUid);
    }
    else
    {
        return calltable[srcUid](hData);
    }

    return false;
}
```

Several different data types are currently supported, including string, binary, and JSON.

JSON example:

```c++

bool getRAMData(quasar_data_handle hData)
{
    MEMORYSTATUSEX memInfo;
    memInfo.dwLength = sizeof(MEMORYSTATUSEX);
    GlobalMemoryStatusEx(&memInfo);
    DWORDLONG totalPhysMem = memInfo.ullTotalPhys;
    DWORDLONG physMemUsed  = memInfo.ullTotalPhys - memInfo.ullAvailPhys;

    std::stringstream ss;
    ss << "{ \"total\": " << totalPhysMem << ", \"used\": " << physMemUsed << " }";

    quasar_set_data_json(hData, ss.str().c_str());

    return true;
}
```

# Data Models #

Quasar supports three different types of data models for data sources.

By default, data sources in Quasar operate on a timer-based subscription model. 

This can be changed by initializing `quasar_data_source_t::refreshMsec` to different values. A positive value means the default timer-based subscription. A value of `0` means client (widget) handled data polling. A value of `-1` means the plugin will signal when data becomes available (ex. from a thread).

See [WebSocket API](WebSocket-API) for details on client messages.

## Timer-based Subscription ##

Enabled by initializing `quasar_data_source_t::refreshMsec` to a positive value.

Multiple clients (widgets) may subscribe to a single data source, which is polled for new data every `quasar_data_source_t::refreshMsec` milliseconds. This new data is then propagated to every subscribed client.

Examples in the above sections are based on this model.

## Signal-based subscription ##

Enabled by initializing `quasar_data_source_t::refreshMsec` to `-1`.

This model supports data sources which require inconsistent timing, as well as data sources which require background processing, such as a producer-consumer thread.

To use this model, functions in `plugin-api/plugin_support.h` required.

Example:

```c++

quasar_data_source_t sources[2] =
    {
      { "some_thread_source", -1, 0 },
      { "some_timer_source", 5000, 0 }
    };

...

quasar_plugin_handle pluginHandle = nullptr;
std::atomic_bool running = true;

void workerThread()
{
    while (running)
    {
        // do the work
        ...

        // signal that data is ready
        quasar_signal_data_ready(pluginHandle, "some_thread_source");

        // call this function if the thread needs to wait for the data to be consumed
        quasar_signal_wait_processed(pluginHandle, "some_thread_source");
    }
}


bool init_func(quasar_plugin_handle handle)
{
    pluginHandle = handle;

    std::thread work(workerThread);
    work.detach();

    return true;
}

bool shutdown_func(quasar_plugin_handle handle)
{
    running = false;

    // Sleep for a while to ensure thread exits
    std::this_thread::sleep_for(std::chrono::milliseconds(500));

    return true;
}
```

## Client Polling ##

Enabled by initializing `quasar_data_source_t::refreshMsec` to `0`.

This data model transfers the responsibility of polling for data to the client (widget). The data source will no longer accept subscribers.

Example:

```c++

quasar_data_source_t sources[2] =
    {
      { "some_polled_source", 0, 0 },
      { "some_timer_source", 5000, 0 }
    };
```

From the client:

```javascript

function poll() {
    var reg = {};

    reg["widget"] = qWidgetName;
    reg["type"] = "poll";
    reg["plugin"] = "some_plugin";
    reg["source"] = "some_polled_source";

    websocket.send(JSON.stringify(reg));
}

```

This model also allows the plugin to signal data ready using `quasar_signal_data_ready()` for asynchronous poll/response timing.

# Custom Settings #

By default, users can enable or disable a data source as well as change its refresh rate from the Settings dialog.

However, a plugin can provide further custom settings by utilizing the plugin_support API (in `plugin_support.h`) and implementing the `create_settings` and `update` functions. These custom settings will appear under the Settings dialog.

Sample code:

```c++

quasar_settings_t* create_custom_settings()
{
    quasar_settings_t* settings = quasar_create_settings();
    quasar_add_bool(settings, "s_levelenabled", "Process Level:", true);
    quasar_add_int(settings, "s_level", "Level:", 1, 30, 1, 1);

    return settings;
}

void custom_settings_update(quasar_settings_t* settings)
{
    g_levelenabled = quasar_get_bool(settings, "s_levelenabled");
    g_level = quasar_get_int(settings, "s_level");
}
```