# DynamicWeather – Third‑Party API

This mod exposes a small public API so other Railroader mods can:
- Read current weather + temperature
- Subscribe to weather/temperature change events
- (Host only) request an immediate weather change

The API lives in the `DynamicWeather` assembly.

## Stability / Versioning

- `DynamicWeatherAPI.ApiVersion` is the compatibility number for this API surface.
- New members may be added over time.
- Existing members should remain source/binary compatible where possible.

## API Surface

Namespace: `DynamicWeather`

Main entry point: `DynamicWeatherAPI`

### Properties

- `int DynamicWeatherAPI.ApiVersion`
- `string DynamicWeatherAPI.ModVersion`
- `bool DynamicWeatherAPI.IsInitialized`
- `bool DynamicWeatherAPI.IsGameStarted`
- `bool DynamicWeatherAPI.IsHost`
- `int DynamicWeatherAPI.CurrentWeatherId`  
  The mod’s current/desired weather id.
- `int DynamicWeatherAPI.AppliedWeatherId`  
  The actual in‑game id applied to `TimeWeather.WeatherId`.
- `float DynamicWeatherAPI.CurrentTemperatureF`
- `bool DynamicWeatherAPI.CanUseSnow`

### Events

- `event EventHandler<WeatherChangedEventArgs> DynamicWeatherAPI.WeatherChanged`
- `event EventHandler<TemperatureChangedEventArgs> DynamicWeatherAPI.TemperatureChanged`

Event args:
- `WeatherChangedEventArgs`
  - `PreviousWeatherId`, `CurrentWeatherId`, `AppliedWeatherId`
  - `TimestampSeconds` (game time seconds)
  - `Source` (where the change came from: e.g. `ApplyWeather`, `ChangeWeather`, `ClientWeatherAlert`)
- `TemperatureChangedEventArgs`
  - `PreviousTempF`, `CurrentTempF`
  - `TimestampSeconds`
  - `Source` (e.g. `HostComputeTemp`, `ClientTempAlert`)

### Methods

- `bool DynamicWeatherAPI.TryRequestWeatherChange(int weatherId, string reason = null)`
  - Host-only.
  - Returns `false` on clients or if the mod isn’t ready.
  - The mod will still apply its own constraints (temperature constraints, snow availability, etc.).

- `IReadOnlyList<ForecastEntry> DynamicWeatherAPI.GetForecastSnapshot()`
  - Returns a copy of the forecast entries (weather id + confidence + optional projected temp).

## Weather IDs

Typical IDs used by this mod:
- `0` Clear
- `1` Partly Clear
- `2` Partly Cloudy
- `3` Fog
- `4` Rain
- `5` Snow
- `6` Cloudy
- `800` Thunderstorm (note: this may apply as rain visually while storm audio plays)

## Example (direct reference)

If your mod project references `DynamicWeather.dll`, you can use the API directly:

```csharp
using DynamicWeather;
using UnityEngine;

public class MyMod
{
    public static void Init()
    {
        Debug.Log($"DynamicWeather API v{DynamicWeatherAPI.ApiVersion}, mod {DynamicWeatherAPI.ModVersion}");

        DynamicWeatherAPI.WeatherChanged += (_, e) =>
        {
            Debug.Log($"Weather changed {e.PreviousWeatherId} -> {e.CurrentWeatherId} (applied {e.AppliedWeatherId}), source={e.Source}");
        };

        DynamicWeatherAPI.TemperatureChanged += (_, e) =>
        {
            Debug.Log($"Temp changed {e.PreviousTempF:0.0}F -> {e.CurrentTempF:0.0}F, source={e.Source}");
        };

        // Host-only request
        if (DynamicWeatherAPI.IsHost)
        {
            DynamicWeatherAPI.TryRequestWeatherChange(4, "Example: force rain");
        }
    }
}
```

## Example (reflection / optional dependency)

If you want your mod to work even when DynamicWeather is not installed, use reflection:

```csharp
using System;
using UnityEngine;

public static class DynamicWeatherOptional
{
    public static void TryHook()
    {
        var apiType = Type.GetType("DynamicWeather.DynamicWeatherAPI, DynamicWeather");
        if (apiType == null)
        {
            Debug.Log("DynamicWeather not found; skipping hook");
            return;
        }

        var apiVersionProp = apiType.GetProperty("ApiVersion");
        var apiVersion = (int)(apiVersionProp?.GetValue(null) ?? 0);
        Debug.Log($"Found DynamicWeather API v{apiVersion}");

        // Access simple properties
        var tempProp = apiType.GetProperty("CurrentTemperatureF");
        var temp = (float)(tempProp?.GetValue(null) ?? float.NaN);
        Debug.Log($"TempF={temp}");

        // Calling methods
        var requestMethod = apiType.GetMethod("TryRequestWeatherChange");
        // bool TryRequestWeatherChange(int weatherId, string reason = null)
        var ok = (bool)(requestMethod?.Invoke(null, new object[] { 0, "Optional reflection call" }) ?? false);
        Debug.Log($"Request result: {ok}");
    }
}
```

## Notes

- Events are raised on both host and clients when they apply weather/temperature changes.
- Don’t assume a specific cadence: in “Super Realistic Mode” the scheduler is intentionally irregular.
