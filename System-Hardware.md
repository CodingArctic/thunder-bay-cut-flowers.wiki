## 1. Hardware

### 1.1 Board

**Seeed XIAO ESP32-S3 Sense**

The XIAO ESP32-S3 Sense is a compact development board with an integrated OV2640/OV5640 camera connector, built-in PSRAM, and Wi-Fi/BLE. The firmware targets this board via:

```cpp
#define CAMERA_MODEL_XIAO_ESP32S3
#include "camera_pins.h"
```

`camera_pins.h` maps all the GPIO constants (`Y2_GPIO_NUM` through `SIOC_GPIO_NUM`, `XCLK`, `PCLK`, `VSYNC`, `HREF`, `PWDN`, `RESET`) to the correct physical pins for this board.

### 1.2 Camera Module

The firmware is written for the **OV5640** with autofocus support, using the [[ESP32_OV5640_AF](https://github.com/0015/ESP32_OV5640_AF)](https://github.com/0015/ESP32_OV5640_AF) library.

| Setting | Value |
|---|---|
| Frame size (capture) | `FRAMESIZE_FHD` (1920×1080) |
| Frame size (config) | `FRAMESIZE_UXGA` initially, then overridden to FHD |
| Pixel format | `PIXFORMAT_JPEG` |
| JPEG quality | `12` (lower = better quality) |
| Grab mode | `CAMERA_GRAB_LATEST` |
| Frame buffer location | PSRAM (falls back to DRAM if PSRAM absent) |
| Frame buffer count | `2` (PSRAM) / `1` (DRAM fallback) |
| XCLK frequency | 10 MHz |

The sensor is configured with vertical flip and horizontal mirror enabled:

```cpp
s->set_vflip(s, 1);
s->set_hmirror(s, 1);
```

For OV3660 sensors specifically, brightness is bumped to `1` and saturation lowered to `-2`.

### 1.3 Autofocus Initialisation

After `esp_camera_init()` succeeds, the OV5640 AF library is started and continuous autofocus mode is enabled:

```cpp
ov5640.start(s);
ov5640.focusInit();
ov5640.autoFocusMode();
```

A 1500 ms settle delay follows before any capture is attempted.

### 1.4 PSRAM

PSRAM is required for full-resolution capture. The firmware detects it at runtime:

```cpp
if (!psramFound()) {
    config.frame_size   = FRAMESIZE_SVGA;
    config.fb_location  = CAMERA_FB_IN_DRAM;
    config.fb_count     = 1;
}
```

Without PSRAM the board falls back to SVGA (800×600) stored in internal RAM.

### 1.5 Power

The device is intended for battery or solar operation. All logic runs once per boot inside `setup()`; `loop()` is empty. Every code path ends with `esp_deep_sleep_start()`, keeping the chip in its lowest power state between shots.

> **Note:** Wi-Fi sleep is explicitly disabled during the active window (`WiFi.setSleep(false)`) to prevent connection instability during the short upload window, then the whole chip sleeps deeply afterwards.

---

## 2. Firmware Overview

### 2.1 Architecture

The firmware is a single-file Arduino sketch (`main.cpp`) structured around one key design principle: **everything runs once, then the chip sleeps**. There is no `loop()`.

```
setup()
  ├── Init camera
  ├── Connect WiFi
  ├── Sync NTP time
  ├── Fetch sunrise/sunset
  ├── Decide: sleep or shoot
  │     ├── shoot → upload → sleep 10 min
  │     └── sleep → sleep until sunrise
  └── (never returns)
```

### 2.2 Source Files

| File | Purpose |
|---|---|
| `main.cpp` | All application logic |
| `camera_pins.h` | GPIO pin mapping for `CAMERA_MODEL_XIAO_ESP32S3` |
| `ESP32_OV5640_AF.h` | Autofocus driver for OV5640 |
| `arduino_secrets.h` | Credentials and coordinates — **not committed to version control** |

### 2.3 Key Functions

**`initCamera()`**
Configures and initialises the camera peripheral via `esp_camera_init()`, applies sensor settings (flip, mirror, frame size), then starts the OV5640 autofocus driver. Returns `false` on any failure, which triggers an immediate 10-minute sleep.

**`captureWithRetry(int attempts)`**
Attempts to grab a frame buffer up to `attempts` times (default 3). On each failure it re-initialises the autofocus module and waits 1 second before retrying. Returns `nullptr` if all attempts fail.

**`getSunTimes(SunTimes &st)`**
Makes an HTTPS GET to `api.sunrise-sunset.org` with the configured latitude, longitude, and `formatted=0` to receive UTC ISO 8601 timestamps. Parses the JSON response with ArduinoJson and stores `sunrise` and `sunset` as `time_t` epoch values in the `SunTimes` struct.

**`isDaylightNow(const SunTimes &st)`**
Calls `getLocalTime()` (which uses the NTP-synced clock), converts to a `time_t`, and returns `true` if `now >= sunrise && now < sunset`.

**`secondsUntilNextSunrise(const SunTimes &st)`**
Computes how many seconds remain until the next sunrise. If the current time is before today's sunrise it returns that delta; otherwise it returns `sunrise + 24h - now`.

**`sendPhotoHTTP()`**
Captures a frame via `captureWithRetry`, assembles a `multipart/form-data` POST body in a single heap-allocated buffer, and sends it to the configured server over HTTPS. Attaches an `x-api-key` header for authentication. Returns the server's response string, or an error token (`"capture_failed"`, `"malloc_failed"`) on local failures.

**`parseUtcTimestamp()` / `utcTmToTimeT()`**
Helper pair that parses an ISO 8601 string into a `time_t`. `utcTmToTimeT` temporarily sets the `TZ` environment variable to `UTC0` before calling `mktime()` to avoid the local timezone being applied twice.

### 2.4 Dependencies

| Library | Used for |
|---|---|
| `esp_camera.h` | Camera hardware driver |
| `WiFi.h` | Wi-Fi station mode |
| `HTTPClient.h` / `WiFiClientSecure.h` | HTTPS GET and POST |
| `esp_sleep.h` | Deep sleep timer |
| `time.h` | NTP sync, `getLocalTime`, `mktime` |
| `ArduinoJson` | Parsing sunrise-sunset API response |
| `ESP32_OV5640_AF.h` | OV5640 autofocus |

---

## 3. Boot Sequence

Every wake from deep sleep runs through the same linear sequence in `setup()`. The chip never reaches `loop()`.

### 3.1 Camera initialisation

`initCamera()` is called first — before Wi-Fi — because there's no point connecting to the network if the camera can't be initialised.

**On failure:** sleep for 10 minutes, then retry.

### 3.2 Wi-Fi connection

Connects to the configured SSID in station mode with a 15-second timeout. If the connection times out the firmware continues rather than sleeping immediately — the sunrise/sunset check and time sync are skipped, but a graceful fallback sleep is still triggered downstream.

### 3.3 NTP time sync

Calls `configTzTime()` with the POSIX timezone string `EST5EDT,M3.2.0,M11.1.0` and waits up to 10 seconds for a valid time from `pool.ntp.org` / `time.nist.gov`. This is essential for the daylight check — without an accurate clock the device can't know whether it's currently between sunrise and sunset.

### 3.4 Fetch sunrise / sunset

Calls `getSunTimes()` which hits the [[sunrise-sunset.org API](https://sunrise-sunset.org/api)](https://sunrise-sunset.org/api) with today's date and the configured GPS coordinates. The response includes UTC timestamps for sunrise and sunset which are parsed and stored as `time_t` epoch values.

**On failure (no Wi-Fi or bad API response):** fall back to a 10-minute sleep rather than guessing.

### 3.5 Daylight check

`isDaylightNow()` compares the current epoch time against `st.sunrise` and `st.sunset`.

**If outside daylight hours:** compute seconds until next sunrise via `secondsUntilNextSunrise()` and sleep exactly that long.

### 3.6 Capture and upload

`sendPhotoHTTP()` is called, which internally calls `captureWithRetry(3)`. The JPEG is POSTed to the configured server endpoint.

### 3.7 Sleep

Regardless of whether the upload succeeded or failed, the device sleeps for 10 minutes before the next cycle.

### 3.8 Sleep duration summary

| Condition | Sleep duration |
|---|---|
| Camera init failed | 10 minutes |
| Sun times fetch failed | 10 minutes |
| Outside daylight hours | Until next sunrise |
| After successful upload | 10 minutes |
| After failed upload | 10 minutes |

---

## 4. Configuration

### 4.1 Secrets file

All sensitive values live in `arduino_secrets.h`, which must be created manually and should **never be committed to version control**. Add it to your `.gitignore`:

```
arduino_secrets.h
```

#### Template

```cpp
// arduino_secrets.h

#define SECRET_SSID        "your_wifi_ssid"
#define SECRET_PASSWORD    "your_wifi_password"

// API key sent as x-api-key header with each upload
#define SECRET_API_KEY     "your_api_key"

// Upload destination (no trailing slash on server name)
#define SECRET_SERVER_NAME "your.server.com"
#define SECRET_SERVER_PATH "/your/upload/path"

// GPS coordinates for sunrise/sunset lookup
#define SECRET_LAT         43.000000
#define SECRET_LNG         -75.000000
```

### 4.2 Compile-time constants

| Constant | Default | Description |
|---|---|---|
| `SLEEP_MINUTES` | `10` | How long to sleep between shots during daylight hours |
| `uS_TO_S_FACTOR` | `1000000ULL` | Microsecond conversion for the sleep timer — do not change |

### 4.3 Timezone

The timezone is hardcoded as a POSIX string:

```cpp
const char* tzEST = "EST5EDT,M3.2.0,M11.1.0";
```

This covers US Eastern time with automatic DST transitions (second Sunday in March → first Sunday in November). To use a different timezone, replace this string with the appropriate POSIX TZ value for your region. A full list is available at [https://github.com/nayarsystems/posix_tz_db](https://github.com/nayarsystems/posix_tz_db).

### 4.4 NTP servers

```cpp
const char* ntpServer1 = "pool.ntp.org";
const char* ntpServer2 = "time.nist.gov";
```

Both are tried; the first to respond wins. These can be changed to a local NTP server if your deployment is on a restricted network.

### 4.5 Camera quality

JPEG quality is set in `initCamera()`:

```cpp
config.jpeg_quality = 12;  // 0 = highest quality, 63 = lowest
```

Lower values produce larger, higher-quality files. At quality `12` on a 1920×1080 frame, typical file sizes are 200–500 KB depending on scene complexity.

### 4.6 Wi-Fi timeout

```cpp
const unsigned long wifiTimeout = 15000;  // milliseconds
```

Increase this on networks with slow DHCP. Decrease it to fail faster if Wi-Fi is unavailable.

---

## 5. API & Upload

### 5.1 Overview

Photos are uploaded as an HTTPS `multipart/form-data` POST. The request is authenticated with a static API key in a custom header.

### 5.2 Request format

```
POST https://<SECRET_SERVER_NAME><SECRET_SERVER_PATH>
Content-Type: multipart/form-data; boundary=Esp32Boundary
x-api-key: <SECRET_API_KEY>

--Esp32Boundary
Content-Disposition: form-data; name="flower"; filename="esp32.jpg"
Content-Type: image/jpeg

<binary JPEG data>
--Esp32Boundary--
```

The form field name is `"flower"` — change this in `sendPhotoHTTP()` if your server expects a different field name.

### 5.3 Implementation notes

The entire multipart body is assembled into a single heap-allocated buffer before sending:

```cpp
uint32_t totalLen = head.length() + fb->len + tail.length();
uint8_t *payload  = (uint8_t*)malloc(totalLen);

memcpy(payload,                           head.c_str(), head.length());
memcpy(payload + head.length(),           fb->buf,      fb->len);
memcpy(payload + head.length() + fb->len, tail.c_str(), tail.length());
```

This means the full JPEG must fit in heap alongside the multipart headers. At FHD resolution with quality 12, this is typically 200–500 KB. The XIAO ESP32-S3 has 8 MB of PSRAM available, so this is not normally a concern.

### 5.4 TLS / certificate verification

TLS certificate verification is disabled:

```cpp
WiFiClientSecure client;
client.setInsecure();
```

This means the connection is encrypted but the server's certificate is not validated against a CA. For a home or private deployment this is generally acceptable. To enable certificate pinning, replace `setInsecure()` with `client.setCACert(rootCACert)` and provide the PEM-encoded root certificate.

### 5.5 Error handling

`sendPhotoHTTP()` returns a string that is one of:

| Return value | Meaning |
|---|---|
| Server response body | Upload succeeded (HTTP 2xx or other) |
| `"capture_failed"` | Camera couldn't produce a frame after 3 attempts |
| `"malloc_failed"` | Heap allocation for the payload buffer failed |
| `""` (empty string) | HTTP POST returned a non-positive response code |

The return value is currently not acted upon — the device sleeps regardless of outcome. If you need retry logic or error reporting, `sendPhotoHTTP()` is the place to add it.

### 5.6 Capture retry logic

Before the POST, `captureWithRetry(3)` is called:

1. Wait 300 ms.
2. Call `esp_camera_fb_get()`.
3. If it fails, re-run `ov5640.start()` / `focusInit()` / `autoFocusMode()`, wait 1 second, and try again.
4. After 3 failures, return `nullptr`.

The 300 ms pre-capture delay gives the sensor time to adjust exposure for the current scene.

---

## 6. Sunrise / Sunset Logic

### 6.1 Why this exists

The camera is intended for outdoor use where shooting at night is useless and wastes power. Rather than using a fixed schedule, the firmware fetches actual sunrise and sunset times for today at your GPS coordinates and sleeps precisely until the next sunrise when the sun is down.

### 6.2 API

Sunrise and sunset times come from the free [[sunrise-sunset.org JSON API](https://sunrise-sunset.org/api)](https://sunrise-sunset.org/api):

```
GET https://api.sunrise-sunset.org/json?lat=<LAT>&lng=<LNG>&formatted=0
```

`formatted=0` returns times as UTC ISO 8601 strings rather than localised human-readable text, which is much easier to parse on the device.

Example response:
```json
{
  "results": {
    "sunrise": "2025-06-01T09:23:14+00:00",
    "sunset":  "2025-06-01T23:58:42+00:00"
  },
  "status": "OK"
}
```

### 6.3 Parsing UTC timestamps

The firmware parses the ISO 8601 strings with `sscanf`:

```cpp
sscanf(buf, "%d-%d-%dT%d:%d:%d", &year, &month, &day, &hour, &minute, &second);
```

The parsed values are assembled into a `struct tm` and converted to a `time_t` epoch using `utcTmToTimeT()`. That function temporarily sets `TZ=UTC0` before calling `mktime()` to prevent the local timezone from being applied to what is already a UTC time:

```cpp
setenv("TZ", "UTC0", 1);
tzset();
time_t t = mktime(&tmUtc);
// restore original TZ ...
```

### 6.4 Daylight check

`isDaylightNow()` calls `getLocalTime()` (which returns the NTP-synced local time), converts it to a `time_t` via `mktime()`, and compares:

```cpp
bool daylight = (now >= st.sunrise && now < st.sunset);
```

Because both `now` and the sunrise/sunset values are stored as UTC epoch integers, the comparison is timezone-independent — it works correctly regardless of DST transitions.

### 6.5 Sleep until next sunrise

`secondsUntilNextSunrise()` handles two cases:

- **Before today's sunrise** (e.g. the device woke just after midnight): returns `st.sunrise - now`.
- **After today's sunset** (e.g. the device woke in the evening): returns `(st.sunrise + 86400) - now`, i.e. tomorrow's sunrise approximated by adding 24 hours.

This approximation is slightly off because sunrise shifts by a minute or two each day, but the device will correct itself on the next wake because it fetches fresh times every cycle.

### 6.6 Fallback behaviour

If the sunrise API call fails (Wi-Fi down, API unreachable, JSON parse error), `st.valid` is `false` and the firmware falls back to a 10-minute sleep rather than attempting to guess daylight status. This avoids shooting at night due to a stale or missing time reference.

---

## 7. Power & Sleep

### 7.1 Deep sleep strategy

The firmware uses ESP32 deep sleep (`esp_deep_sleep_start()`) as the default state. The chip is only awake for the few seconds needed to connect to Wi-Fi, fetch sun times, capture a photo, and upload it. Every code path — including error paths — ends in a sleep call.

```cpp
esp_sleep_enable_timer_wakeup(sleepSeconds * uS_TO_S_FACTOR);
esp_deep_sleep_start();
```

In deep sleep the ESP32 draws approximately 10–20 µA (plus any quiescent current from the camera module and supporting circuitry).

### 7.2 Wake sources

Only the internal timer wakeup is used. There are no GPIO wakeup pins configured. Wakeup intervals:

| Situation | Wake interval |
|---|---|
| Normal daytime operation | 10 minutes (`SLEEP_MINUTES`) |
| Camera or API failure | 10 minutes |
| Nighttime | Calculated seconds until next sunrise |

### 7.3 Active window power budget

During the active window the main consumers are:

| Component | Approximate current |
|---|---|
| ESP32-S3 (Wi-Fi active) | ~240 mA peak, ~100 mA average |
| OV5640 camera | ~40–60 mA |
| Total active | ~150–300 mA |

A typical active window (Wi-Fi connect + NTP + API fetch + capture + upload) takes roughly 5–10 seconds.

### 7.4 Wi-Fi sleep disabled

Wi-Fi modem sleep is explicitly disabled during the active window:

```cpp
WiFi.setSleep(false);
```

Modem sleep can cause intermittent disconnections during the short upload window. Since the chip deep sleeps immediately afterwards anyway, there's no power benefit to enabling modem sleep here.

### 7.5 Camera settle time

A 1500 ms delay is inserted after autofocus initialisation:

```cpp
delay(1500);
```

This accounts for exposure settling. It adds to the active window duration but improves image quality in variable lighting conditions.

### 7.6 Reducing active time

To shorten the active window and reduce power consumption:

- Lower the NTP sync timeout (currently 10 000 ms) if your network is fast.
- Reduce the Wi-Fi connection timeout (currently 15 000 ms).
- Reduce `captureWithRetry` attempts from 3 to 1 if the camera is reliable.
- Remove the 300 ms pre-capture delay if exposure is acceptable without it.

### 7.7 Increasing sleep interval

Change `SLEEP_MINUTES` in `main.cpp`:

```cpp
#define SLEEP_MINUTES 10
```

At 10-minute intervals during a 12-hour day the device takes up to ~72 photos per day. At 30-minute intervals this drops to ~24 photos, significantly extending battery life.

---

*Last Updated April 2026 | Team Thunder Bay | ISTE 501*