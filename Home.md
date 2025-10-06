# Kippy Home Assistant Wiki

This page documents the entities exposed by the Kippy integration and the controls you can adjust inside Home Assistant. It is based on the current implementation in this repository.

## Device update interval

The **Kippy devices update frequency** number entity controls how often the integration refreshes data for every tracker on the account. It defaults to **15 minutes** and accepts any value from **1 to 1440 minutes** in one-minute steps.

### Adjusting in Home Assistant

1. Open **Settings → Devices & Services → Kippy**.
2. Locate the `Kippy devices update frequency` number entity in the `Kippy options` menu.
3. Enter the desired number of minutes; the integration immediately applies the new interval to future API refreshes.

## User-editable options per pet

These controls let you tune how the tracker behaves or trigger manual refreshes.

| Entity | Platform | What it controls | Details |
| --- | --- | --- | --- |
| GPS Activation | Switch | Whether the tracker powers on GPS after each scheduled contact. | Mirrors the **GPS activation** toggle under the **AUTOMATIC UPDATE** menu in the Kippy app. Uses the `gpsOnDefault` flag so the tracker wakes up with GPS enabled when on.|
| GPS automatic update frequency (hours) | Number | How often the tracker schedules GPS updates. | Accepts 1–24 hours and updates the Kippy schedule through `modify_kippy_settings`. Mirrors the **UPDATE FREQUENCY** time under the **AUTOMATIC UPDATE** menu in the Kippy app.|
| Energy Saving | Switch | Enables or disables energy-saving mode on the tracker. | Sends an API call to toggle `energySavingMode`; pending state is reported until the tracker confirms the change. This will only update onto the Kippy device once the next GPS update is done (just like in the app).|
| Live tracking | Switch | Starts or stops real-time tracking. | Issues a `kippymap_action` to request live updates. Disabled while the tracker is in energy-saving mode.|
| Ignore LBS updates | Switch | Ignores low-accuracy LBS positions when a GPS fix is already available. | Only affects how the integration processes map updates; no call is sent to the API. This will stop the tracking location from widly changing if a low accuracy update is received from a mobile phone tower rather than a GPS fix.|
| Idle update frequency (minutes) | Number | How often the integration polls map data when the tracker is idle. | Accepts whole minutes (≥1). Adjusts the coordinator refresh interval so longer values reduce API traffic. This is mostly so that the HA integration keeps in sync of actions taken in the Kippy app so those changes can sync with the integration.|
| Live update frequency (seconds) | Number | How frequently map data is pulled while live tracking is active. | Accepts whole seconds (≥1). Keeps the polling aggressive during live sessions. FYI the Kippy app polls every 5 seconds when Live tracking is enabled and the app is open.|
| Activity refresh delay (minutes) | Number | Delay between the tracker’s scheduled contact and the follow-up activity refresh. | Accepts whole minutes and reschedules the background timer used to sync activity metrics.|
| Refresh map attributes | Button | Immediately fetches the latest map/location payload for a pet. | Calls `kippymap_action` once and feeds the response to the map coordinator.|
| Refresh activities | Button | Manually refreshes today’s activity metrics. | E.g. steps, calories, etc.|
| Refresh pets | Button | Reloads the config entry to pick up new pets or settings. | Triggers a config entry reload; unavailable when the entry is not loaded.|

## Entity reference

### Device tracker

| Entity | Description |
| --- | --- |
| Kippy `<Pet name>` | Location entity exposing the current GPS position, accuracy, altitude, battery level, and raw API attributes for the tracker.|

### Sensors

#### Service & identity

| Entity | Description |
| --- | --- |
| Days Until Expiry | Remaining subscription days. Shows `Expired` once the API reports zero or more remaining days.|
| Pet Type | Pet species reported by Kippy (dog or cat).|
| Kippy ID | Diagnostic identifier for the hardware.|
| IMEI | Tracker IMEI for troubleshooting.|

#### Battery & operation

| Entity | Description |
| --- | --- |
| Battery Level | Battery percentage reported by the tracker.|
| Energy Saving Status | Energy saving state: `on`, `off`, or a pending version while waiting for the `Next Contact` time.|
| Operating Status | Current operating mode (`idle`, `live`, or `energy_saving`).|
| Localization Technology | How the latest position was determined (GPS, Wi-Fi, or LBS).|
| Distance from Home | Distance between the tracker and Home Assistant’s configured location using the best known fix.|

#### Contact & fix timestamps (diagnostic)

| Entity | Description |
| --- | --- |
| Last Contact | Timestamp of the last successful contact with Kippy’s servers.|
| Next Contact | Expected time of the next scheduled check-in, calculated from the last contact plus the configured update frequency.|
| Last Fix | Timestamp of the latest location fix from any technology.|
| Last GPS Fix | Timestamp of the latest GPS fix.|
| Last LBS Fix | Timestamp of the latest low-accuracy LBS fix.|

#### Activity metrics (daily totals)

These sensors aggregate today’s metrics. Duration-based sensors respect your Home Assistant unit settings.

| Entity | Unit | Description |
| --- | --- | --- |
| Steps | steps | Total steps counted today.|
| Calories | kcal | Estimated calories burned today.|
| Run | time | Minutes spent running.|
| Walk | time | Minutes spent walking.|
| Sleep | time | Minutes spent sleeping.|
| Rest | time | Minutes spent resting.|
| Play | time | Minutes spent playing.|
| Relax | time | Minutes spent relaxing.|
| Jumps | jumps | Jump count recorded today.|
| Climb | time | Minutes spent climbing.|
| Grooming | time | Minutes spent grooming.|
| Eat | time | Minutes spent eating.|
| Drink | time | Minutes spent drinking.|

### Binary sensors

| Entity | Description | Details |
| --- | --- | --- |
| Firmware Upgrade available | Indicates when the tracker reports a firmware update is pending. | **Note** the firmware can only be upgraded by using the Kippy app connected to the device via Bluetooth.|

### Numbers

Numbers appear on the **Number** platform and can be automated in Home Assistant.

| Entity | Range | Description |
| --- | --- | --- |
| GPS automatic update frequency (hours) | 1–24 (step 1) | Adjusts the tracker’s automatic GPS schedule.|
| Idle update frequency (minutes) | ≥1 (step 1) | Sets the polling interval used while idle.|
| Live update frequency (seconds) | ≥1 (step 1) | Sets the polling interval during live tracking.|
| Activity refresh delay (minutes) | ≥0 (step 1) | Sets how long the integration waits after the scheduled contact before refreshing activity data.|

### Switches

| Entity | Description |
| --- | --- |
| GPS Activation | Controls whether GPS powers on during regular check-ins.|
| Energy Saving | Toggles the tracker’s energy-saving operating mode.|
| Live tracking | Starts or stops the real-time tracking session via the API.|
| Ignore LBS updates | Keeps the integration from overwriting GPS fixes with lower-accuracy LBS reports.|

### Buttons

| Entity | Description |
| --- | --- |
| Refresh map attributes | Requests an immediate map update for the selected pet.|
| Refresh activities | Refreshes today’s activity data for the pet.|
| Refresh pets | Reloads the integration entry to discover new pets and refresh settings.|

### Availability notes

* Entities other than the service and identity sensors only appear when the tracker’s subscription is active. The integration suppresses most map, switch, and activity entities when the API reports an expired subscription (`expired_days >= 0`).
* The **Ignore LBS updates** switch only affects Home Assistant’s data processing. It does not change the tracker’s behaviour or call the API.
* Timestamp sensors and activity metrics rely on the map and activity coordinators. If Kippy does not return data for a period of time those entities may show `unknown` until the next successful update.