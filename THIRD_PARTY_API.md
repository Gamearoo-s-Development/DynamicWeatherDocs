# DynamicWeather – Third‑Party API

This mod exposes a small public API so other Railroader mods can:
- Read current weather, temperature, season, and day‑of‑year
- Subscribe to weather/temperature change events
- (Host only) request an immediate weather change

The API lives in the `DynamicWeather` assembly.

## Stability / Versioning

- `DynamicWeatherAPI.ApiVersion` is the compatibility number for this API surface (**current value: `3`** — includes season helpers and forecast temperature on snapshots).
- New members may be added over time.
- Existing members should remain source/binary compatible where possible.

## API Surface

Namespace: `DynamicWeather`

Main entry point: `DynamicWeatherAPI`

### Properties

- `int DynamicWeatherAPI.ApiVersion`
- `string DynamicWeatherAPI.ModVersion` — assembly version string (or `"unknown"` on failure)
- `bool DynamicWeatherAPI.IsInitialized` — `Main.config` is non‑null
- `bool DynamicWeatherAPI.IsGameStarted`
- `bool DynamicWeatherAPI.IsHost`
- `int DynamicWeatherAPI.CurrentWeatherId`  
  The mod’s stored/planned weather id (`Main.config.CurrentWeather`) when config is loaded; otherwise falls back to `TimeWeather.WeatherId`. May differ from applied id in edge cases (e.g. storms).
- `int DynamicWeatherAPI.AppliedWeatherId`  
  The id actually applied in‑game: `TimeWeather.WeatherId`.
- `float DynamicWeatherAPI.CurrentTemperatureF`  
  Host‑computed temperature in °F. May be **`float.NaN`** if unavailable or the mod isn’t ready.
- `bool DynamicWeatherAPI.CanUseSnow`  
  Whether snow is allowed (e.g. LegosWinterWonderland present and enabled).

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

- `string DynamicWeatherAPI.GetSeasonName()`  
  Returns one of **`Winter`**, **`Spring`**, **`Summer`**, **`Autumn`** from the mod’s season model (uses `Main.gameDateTime` / `TimeWeather.Now` and `Main.config`). If config is null, returns **`Spring`**.

- `int DynamicWeatherAPI.GetCurrentDayOfYear()`  
  **0‑based** day index within the configured in‑game year (after season offset / hemisphere). Returns **`0`** if config is null or on error.

- `bool DynamicWeatherAPI.TryRequestWeatherChange(int weatherId, string reason = null)`  
  Host‑only. Returns `false` on clients or if the mod isn’t ready.  
  The mod still applies its own constraints (temperature rules, snow availability, etc.).

- `IReadOnlyList<ForecastEntry> DynamicWeatherAPI.GetForecastSnapshot()`  
  Read‑only copy of forecast slots: weather id, confidence, optional projected temperature.

### Types

- `ForecastEntry` (readonly struct)
  - `int WeatherId`
  - `int Confidence`
  - `float? TempF` — projected temperature in °F when present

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

        if (DynamicWeatherAPI.ApiVersion >= 3)
        {
            Debug.Log($"Season={DynamicWeatherAPI.GetSeasonName()}, dayOfYear={DynamicWeatherAPI.GetCurrentDayOfYear()}");
        }

        DynamicWeatherAPI.WeatherChanged += (_, e) =>
        {
            Debug.Log($"Weather changed {e.PreviousWeatherId} -> {e.CurrentWeatherId} (applied {e.AppliedWeatherId}), source={e.Source}");
        };

        DynamicWeatherAPI.TemperatureChanged += (_, e) =>
        {
            Debug.Log($"Temp changed {e.PreviousTempF:0.0}F -> {e.CurrentTempF:0.0}F, source={e.Source}");
        };

        var t = DynamicWeatherAPI.CurrentTemperatureF;
        if (!float.IsNaN(t))
            Debug.Log($"TempF={t:0.0}");

        foreach (var row in DynamicWeatherAPI.GetForecastSnapshot())
            Debug.Log($"Forecast: id={row.WeatherId} conf={row.Confidence} tempF={row.TempF}");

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

        if (apiVersion >= 3)
        {
            var seasonMethod = apiType.GetMethod("GetSeasonName", Type.EmptyTypes);
            var dayMethod = apiType.GetMethod("GetCurrentDayOfYear", Type.EmptyTypes);
            var season = (string)(seasonMethod?.Invoke(null, null) ?? "");
            var day = (int)(dayMethod?.Invoke(null, null) ?? 0);
            Debug.Log($"Season={season}, dayOfYear={day}");
        }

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
- Prefer checking `ApiVersion >= 3` before relying on `GetSeasonName` / `GetCurrentDayOfYear` if your mod might run against older Dynamic Weather builds.
