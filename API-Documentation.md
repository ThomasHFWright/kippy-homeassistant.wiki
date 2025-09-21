# Kippy API Documentation

This document summarizes the Kippy endpoints that the Home Assistant integration uses today so you can reproduce the same calls
in tools such as Postman. All paths are relative to the production host `https://prod.kippyapi.eu`.

> **Disclaimer**
> The payloads below describe the shapes we actively consume in the integration and tests. The live API may include additional
> fields. When in doubt, prefer the response body you receive from your account.

## Conventions

* **HTTP method** – Every call is an HTTP `POST` with a JSON body and the shared headers listed below.
* **Return code** – In addition to the HTTP status, the API reports success or failure in a top-level `return` (sometimes
  `Result`) field. Successful responses use `0` or `true`.

## Response value mappings

The integration normalizes several API values to human-readable text. These tables list every mapping we currently rely on.

### Return codes

| Raw value | Meaning | Notes |
| --------- | ------- | ----- |
| `0`, `true` | Request accepted | Appears in most successful responses |
| `false` | Subscription inactive | Returned when map actions are requested for an expired subscription |
| `4`, `13` | Malformed payload | Re-send the request with valid data |
| `6` | Authorization expired | Repeat the login flow, then retry the original request |
| `108` | Invalid credentials | Double-check the email/password pair |

### Operating status codes

| Raw value | Normalized label | Description |
| --------- | ---------------- | ----------- |
| `1` | `idle` | Tracker is idle and using the scheduled refresh interval |
| `5` | `live` | Live tracking is active |
| `18` | `energy_saving` | Tracker is in energy-saving mode |

### Localization technology codes

| Raw value | Normalized label | Description |
| --------- | ---------------- | ----------- |
| `1` | `LBS (Low accuracy)` | Location derived from the cellular network |
| `2` | `GPS` | GPS fix |
| `3` | `Wifi` | Wi-Fi assisted fix |

### Pet kind values

| Raw value | Normalized label | Description |
| --------- | ---------------- | ----------- |
| `4` | `dog` | Dog profile |
| `3` | `cat` | Cat profile |

The official client retries once when it sees return code `6`. In Postman you should log in again and retry the original request
if you see the same code.

## Shared headers

Send the following headers with every call:

```http
Content-Type: text/plain; charset=utf-8
Accept: application/json, */*;q=0.8
User-Agent: kippy-ha/0.1 (+aiohttp)
```

## Authentication – `POST /v2/login.php`

The login step hashes the password locally (SHA256 and MD5) and submits the digests alongside device metadata. On success the API
returns two tokens (`app_code` and `app_verification_code`) that must accompany every subsequent request.

**Request body**

| Field | Type | Description |
| ----- | ---- | ----------- |
| `login_email` | string | Account email address |
| `login_password_hash` | string | SHA256 hash of the plaintext password |
| `login_password_hash_md5` | string | MD5 hash of the plaintext password |
| `app_identity` | string | Constant client identity (`"evo"`) |
| `app_identity_evo` | string | Secondary identity used by the official app (`"1"`) |
| `platform_device` | string | Platform identifier (`"10"`) |
| `app_version` | string | Declared client version (`"2.9.9"`) |
| `timezone` | number | Offset from UTC in hours (defaults to `1.0`) |
| `phone_country_code` | string | Country code (`"1"`) |
| `token_device` | string/null | Device push token (the integration submits `null`) |
| `device_name` | string | Friendly device name (`"homeassistant"`) |

### Example request

```json
{
  "login_email": "user@example.com",
  "login_password_hash": "hashedpassword1234567890qwerty",
  "login_password_hash_md5": "hashedpasswordmd51234567890",
  "app_identity": "evo",
  "app_identity_evo": "1",
  "platform_device": "10",
  "app_version": "2.9.9",
  "timezone": 1.0,
  "phone_country_code": "1",
  "token_device": null,
  "device_name": "homeassistant"
}
```

**Successful response fields**

| Field | Type | Description |
| ----- | ---- | ----------- |
| `return` | number/bool | `0` or `true` on success |
| `app_code` | string | Session token appended to all authenticated payloads |
| `app_verification_code` | string | Additional verification token appended to all authenticated payloads |
| `token`, … | varies | The API may return extra account metadata not currently used by the integration |

If the response reports `return: 108`, double-check your email/password pair. A `return` of `6` means the session expired—repeat
this call and then retry the original request.

### Example success response

```json
{
  "return": 0,
  "app_code": "appcode12345",
  "app_verification_code": "appverificationcode1234567890",
  "userID": "123456",
  "email": "user@example.com",
  "timezone": 1,
  "expires_in": 86400
}
```

### Example error response

```json
{
  "return": 108,
  "error": "Invalid username or password"
}
```

## Authenticated payload template

All other endpoints start from the following JSON structure and add endpoint-specific fields:

```json
{
  "app_code": "<from login>",
  "app_verification_code": "<from login>",
  "app_identity": "evo"
}
```

## `POST /v2/GetPetKippyList.php`

Retrieves the pets and tracker metadata tied to the account.

**Request additions**

| Field | Type | Description |
| ----- | ---- | ----------- |
| `app_sub_identity` | string | Required by this endpoint (`"evo"`) |

### Example request

```json
{
  "app_code": "appcode12345",
  "app_verification_code": "appverificationcode1234567890",
  "app_identity": "evo",
  "app_sub_identity": "evo"
}
```

**Response shape**

The server returns `{"data": [...]}` where each element describes a pet and its tracker. The integration uses the following
fields today:

| Field | Type | Notes |
| ----- | ---- | ----- |
| `petID` | string/integer | Primary pet identifier reused by other endpoints |
| `petName` | string | Display name |
| `kippyID` | string/integer | Tracker identifier passed to the map and settings endpoints |
| `kippyIMEI` | string | Tracker IMEI surfaced in diagnostics |
| `expired_days` | number/string | Negative numbers indicate an active subscription; non-negative values are treated as expired |
| `petKind` | string | Species code (`"4"` = dog, `"3"` = cat) |
| `gpsOnDefault` | number/bool | Whether GPS activates automatically (1/true = enabled). The API sometimes returns `enableGPSOnDefault`; the client maps it to this field |
| `updateFrequency` | number | Scheduled GPS refresh interval in hours |
| `energySavingMode` | number/bool | Current energy-saving flag reported by the tracker |
| `energySavingModePending` | bool | Indicates whether a requested energy-saving change is still pending |
| `battery` / `batteryLevel` | number | Battery percentage when map data is not yet available |
| `imageCloudURL` | string | Avatar URL displayed in Home Assistant |

### Example success response

```json
{
  "return": 0,
  "data": [
    {
      "petID": "12345",
      "petName": "Rex",
      "kippyID": "54321",
      "kippyIMEI": "765438012345678",
      "expired_days": -12,
      "petKind": "4",
      "gpsOnDefault": 1,
      "updateFrequency": 2,
      "energySavingMode": 0,
      "energySavingModePending": false,
      "batteryLevel": 78,
      "imageCloudURL": "https://cdn.kippy.eu/pets/12345/avatar.jpg"
    },
    {
      "petID": "54321",
      "petName": "Fluffy",
      "kippyID": "65432",
      "kippyIMEI": "765438012345679",
      "expired_days": 3,
      "petKind": "3",
      "enableGPSOnDefault": "true",
      "updateFrequency": "1.0",
      "energySavingMode": 1,
      "energySavingModePending": true,
      "battery": 54,
      "device_kippy_id": "87654"
    }
  ]
}
```

Other identifiers (such as `device_kippy_id`) may appear. The integration normalizes them internally and treats them as aliases
of the fields above.

## `POST /v2/kippymap_action.php`

Fetches the latest tracker position, operating status, and telemetry. Include the tracker id from the pet list along with any
optional command you want to perform.

**Request additions**

| Field | Type | Description |
| ----- | ---- | ----------- |
| `kippy_id` | integer | Tracker identifier from the pet list |
| `do_sms` | integer | Set to `0` or `1` to control whether the API should trigger its SMS fallback (the integration sends `1`) |
| `app_action` | integer (optional) | Use `2` to start live tracking or `1` to stop it |
| `geofence_id` | integer (optional) | Targets a specific geofence when combined with an action |

### Example request – poll current location

```json
{
  "app_code": "appcode12345",
  "app_verification_code": "appverificationcode1234567890",
  "app_identity": "evo",
  "kippy_id": 67890,
  "do_sms": 1
}
```

**Response shape**

The API either returns a dictionary directly or wraps it in a `data` key. The integration normalizes the payload to the fields
below:

| Field | Type | Notes |
| ----- | ---- | ----- |
| `gps_latitude`, `gps_longitude` | float | Converted from raw `lat`/`lng` values |
| `gps_accuracy` | number | Horizontal accuracy in meters (from the raw `radius`) |
| `gps_altitude` | number | Altitude in meters |
| `localization_technology` | string | Human readable fix type (`GPS`, `Wifi`, `LBS (Low accuracy)`) |
| `battery` | number | Latest battery percentage |
| `contact_time` | unix time | Timestamp of the last contact with the service |
| `fix_time`, `gps_time`, `lbs_time` | unix time | Timestamps for the last general, GPS, and LBS fixes |
| `operating_status` | string | `idle`, `live`, or `energy_saving` depending on the raw numeric status |

### Example success response

```json
{
  "return": 0,
  "data": {
    "lat": 45.464211,
    "lng": 9.191383,
    "radius": 12,
    "altitude": 102,
    "localization_tecnology": "2",
    "battery": 72,
    "operating_status": 1,
    "contact_time": 1714387200,
    "fix_time": 1714383600,
    "gps_time": 1714383600,
    "lbs_time": 0
  }
}
```

### Normalized fields returned to Home Assistant

```json
{
  "gps_latitude": 45.464211,
  "gps_longitude": 9.191383,
  "gps_accuracy": 12,
  "gps_altitude": 102,
  "localization_technology": "GPS",
  "battery": 72,
  "operating_status": "idle",
  "contact_time": 1714387200,
  "fix_time": 1714383600,
  "gps_time": 1714383600,
  "lbs_time": 0
}
```

### Variation – start live tracking

**Request**

```json
{
  "app_code": "appcode12345",
  "app_verification_code": "appverificationcode1234567890",
  "app_identity": "evo",
  "kippy_id": 67890,
  "do_sms": 1,
  "app_action": 2
}
```

**Response**

```json
{
  "return": 0,
  "data": {
    "operating_status": 5,
    "live_position_seconds_remaining": 300
  }
}
```

### Variation – stop live tracking

**Request**

```json
{
  "app_code": "appcode12345",
  "app_verification_code": "appverificationcode1234567890",
  "app_identity": "evo",
  "kippy_id": 67890,
  "do_sms": 1,
  "app_action": 1
}
```

**Response**

```json
{
  "return": 0,
  "data": {
    "operating_status": 1
  }
}
```

### Variation – geofence action

**Request**

```json
{
  "app_code": "appcode12345",
  "app_verification_code": "appverificationcode1234567890",
  "app_identity": "evo",
  "kippy_id": 67890,
  "do_sms": 1,
  "app_action": 2,
  "geofence_id": 314
}
```

**Response**

```json
{
  "return": 0,
  "data": {
    "geofence_id": 314,
    "operating_status": 5,
    "message": "Live tracking started for geofence 314"
  }
}
```

If the tracker subscription is inactive the server answers with `{"return": false}` and omits the telemetry.

## `POST /v2/kippymap_modifyKippySettings.php`

Updates tracker configuration such as GPS cadence and energy-saving mode.

**Request additions**

| Field | Type | Description |
| ----- | ---- | ----------- |
| `modify_kippy_id` | integer | Target tracker id |
| `update_frequency` | number (optional) | Automatic GPS update interval in hours (integer or single decimal) |
| `gps_on_default` | boolean (optional) | Whether GPS should auto-activate after each contact |
| `energy_saving_mode` | integer (optional) | `1` to enable energy saving, `0` to disable |

### Example request – change update frequency

```json
{
  "app_code": "appcode12345",
  "app_verification_code": "appverificationcode1234567890",
  "app_identity": "evo",
  "modify_kippy_id": 67890,
  "update_frequency": 2.0
}
```

### Example success response

```json
{
  "return": 0,
  "update_frequency": 2.0
}
```

### Variation – toggle GPS default

**Request**

```json
{
  "app_code": "appcode12345",
  "app_verification_code": "appverificationcode1234567890",
  "app_identity": "evo",
  "modify_kippy_id": 67890,
  "gps_on_default": true
}
```

**Response**

```json
{
  "return": 0,
  "gps_on_default": true
}
```

### Variation – toggle energy saving mode

**Request**

```json
{
  "app_code": "appcode12345",
  "app_verification_code": "appverificationcode1234567890",
  "app_identity": "evo",
  "modify_kippy_id": 67890,
  "energy_saving_mode": 1
}
```

**Response**

```json
{
  "return": 0,
  "energy_saving_mode": 1,
  "energySavingModePending": true
}
```

**Response expectations**

The integration expects the server to echo any updated fields (for example `{"update_frequency": 2.0}`) together with the
standard `return` code so it can update the UI immediately.

## `POST /v2/vita/get_activities_cat.php`

Retrieves recent activity metrics for a specific pet across a date range.

**Request additions**

| Field | Type | Description |
| ----- | ---- | ----------- |
| `petID` | integer | Pet identifier from the pet list |
| `activityID` | integer | Always `0` to request all activities |
| `fromDate` / `toDate` | integer | Start and end timestamps in seconds (midnight UTC for the requested window) |
| `timeDivisions` | string | Aggregation level: `"h"`, `"d"`, or `"w"` (the helper converts the numeric choice to these strings) |
| `formulaGroup` | string | Always `"SUM"` |
| `tID` | integer | Static value `1` required by the endpoint |
| `timezone` | number | Current timezone offset in hours |
| `weeks` | string | JSON array of ISO week/year pairs covering the requested window |

### Example request

```json
{
  "app_code": "appcode12345",
  "app_verification_code": "appverificationcode1234567890",
  "app_identity": "evo",
  "petID": 12345,
  "activityID": 0,
  "fromDate": 1713744000,
  "toDate": 1714348800,
  "timeDivisions": "d",
  "formulaGroup": "SUM",
  "tID": 1,
  "timezone": 2.0,
  "weeks": "[{\"week\": 16, \"year\": 2024}]"
}
```

**Response shape**

The integration normalizes the payload to:

```json
{
  "activities": [...],
  "avg": {...},
  "health": {...}
}
```

`activities` can appear in several forms:

1. **Daily entries** – Each element includes a `date` (or `day`) and metrics such as `steps`, `calories`, `run`, `walk`, `sleep`,
   `rest`, `play`, `relax`, `jumps`, `climb`, `grooming`, `eat`, and `drink`.
2. **Grouped metrics** – Each element supplies an `activity` name with a nested `data` list. Entries contain a `timeCaption`
   along with fields like `valueMinutes`, `minutes`, or `count`.
3. **Nested activity lists** – Daily records may include an `activities` list where each item references a metric by name and
   carries the actual value inside a `value`, `minutes`, `duration`, or `total` field.

### Example success response

```json
{
  "return": 0,
  "data": {
    "activities": [
      {
        "date": "2024-04-28",
        "steps": 10345,
        "calories": 560,
        "run": 15,
        "walk": 35,
        "sleep": 480,
        "activities": [
          {
            "activity": "run",
            "minutes": 15
          },
          {
            "activity": "walk",
            "minutes": 35
          }
        ]
      },
      {
        "activity": "sleep",
        "data": [
          {
            "timeCaption": "Night",
            "valueMinutes": 420
          },
          {
            "timeCaption": "Day",
            "valueMinutes": 60
          }
        ]
      }
    ],
    "avg": {
      "steps": 9800,
      "sleep": 460
    },
    "health": {
      "score": 82,
      "status": "good"
    }
  }
}
```

### Normalized payload exposed by the integration

```json
{
  "activities": [
    {
      "date": "2024-04-28",
      "steps": 10345,
      "calories": 560,
      "run": 15,
      "walk": 35,
      "sleep": 480,
      "activities": [
        {
          "activity": "run",
          "minutes": 15
        },
        {
          "activity": "walk",
          "minutes": 35
        }
      ]
    },
    {
      "activity": "sleep",
      "data": [
        {
          "timeCaption": "Night",
          "valueMinutes": 420
        },
        {
          "timeCaption": "Day",
          "valueMinutes": 60
        }
      ]
    }
  ],
  "avg": {
    "steps": 9800,
    "sleep": 460
  },
  "health": {
    "score": 82,
    "status": "good"
  }
}
```

## Typical workflow

1. **Login** – Call `/v2/login.php` with the hashed password payload to obtain `app_code` and `app_verification_code`.
2. **List pets** – Call `/v2/GetPetKippyList.php` and choose a pet. Record its `petID` and `kippyID`.
3. **Fetch location** – Call `/v2/kippymap_action.php` with `kippy_id` to retrieve GPS data, timestamps, and battery status.
4. **Adjust settings** – Call `/v2/kippymap_modifyKippySettings.php` with the fields you need to change.
5. **Review activity** – Call `/v2/vita/get_activities_cat.php` for the same `petID` to download the activity breakdown.

Following this sequence mirrors the integration’s normal update cycle and provides a reliable baseline for Postman collections or
automated regression suites.