# Dive widget forecast API v1

Android apps in the same profile as Dive can read its cached widget forecast. In Dive, enable **Settings → Home-screen widget → Share widget forecast**. The **About the widget API** link next to the switch explains access and shows the address for the installed build. The forecast follows the selected area and widget seabed depth even when no widget is pinned. To refresh the cache on demand, open Dive and refresh its forecast.

## Request access

Declare the provider authority in the client manifest for package visibility on Android 11 and later.

```xml
<queries>
    <provider android:authorities="dev.dive.app.forecast" />
</queries>
```

For an independently signed client, start Dive’s consent activity for a result from a screen the user is interacting with.

```kotlin
val requestAccess = registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->
    if (result.resultCode == Activity.RESULT_OK) {
        val uri = result.data?.data
        if (uri != null && uri == Uri.parse("content://dev.dive.app.forecast/v1/widget")) {
            contentResolver.takePersistableUriPermission(uri, Intent.FLAG_GRANT_READ_URI_PERMISSION)
        }
    }
}
// Launch in response to a user action. Handle ActivityNotFoundException for older or absent Dive versions.
requestAccess.launch(Intent().setClassName("dev.dive.app", "dev.dive.app.WidgetForecastAccessActivity"))
```

The user confirms the requesting app in Dive. Taking the persisted grant keeps it across restarts. A client signed with Dive’s signing certificate can instead declare the `dev.dive.app.permission.READ_WIDGET_FORECAST` permission and use the API when sharing is on. Turning sharing off revokes independently signed apps’ grants. Handle a denied query by asking the user to enable sharing or request access again.

## Read the forecast

Run the query off the client’s main thread. Set selection, selection arguments and sort order to null. Use a projection with the columns you need, or pass null for all fields.

```kotlin
val uri = Uri.parse("content://dev.dive.app.forecast/v1/widget")
contentResolver.query(uri, arrayOf("status", "hour_epoch_ms", "wave_height_m"), null, null, null)?.use { rows ->
    while (rows.moveToNext()) {
        val status = rows.getString(0)
        val hour = if (rows.isNull(1)) null else rows.getLong(1)
        val waveHeight = if (rows.isNull(2)) null else rows.getDouble(2)
        // Pass status, hour and waveHeight to your UI.
    }
}
```

| Column | Type | Meaning |
| --- | --- | --- |
| `status` | Text | `available`, `stale`, `unavailable`, or `busy` |
| `site_id` | Text | Dive’s stable forecast-area ID |
| `site_name` | Text | Area name in Dive’s selected language |
| `depth_m` | Real | Assumed seabed depth in metres |
| `fetched_at_epoch_ms` | Integer or null | UTC epoch milliseconds when Dive fetched the cached forecast |
| `hour_epoch_ms` | Integer or null | UTC epoch milliseconds marking the start of the forecast hour |
| `offset_hours` | Integer or null | 0 for the current hour, through 6 for the last outlook hour |
| `visibility_estimate_m` | Real or null | Modeled visibility at the selected depth, in metres |
| `wave_height_m` | Real or null | Modeled wave height in metres |
| `pressure_msl_hpa` | Real or null | Current-hour mean sea-level pressure in hPa |
| `pressure_change_3h_hpa` | Real or null | Current pressure minus pressure three hours earlier, in hPa |
| `sea_state` | Text or null | Current-hour `calmer`, `mixed`, or `rougher` classification |

`available` returns the current hour and six outlook rows in chronological order. Missing readings stay null, including gaps within the outlook. The three other statuses return one row with null hour and readings. `stale` means the cache failed Dive’s freshness check. `unavailable` means there is no usable current forecast hour. `busy` means the local cache was briefly locked. Try again later.

Reads use Dive’s local cache and do not cause a network request. Only widget forecast fields are shared. Treat the readings as model estimates.
