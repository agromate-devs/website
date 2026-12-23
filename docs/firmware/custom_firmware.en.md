---
title: Customizing the firmware
description: Build the firmware from source to change pins, intervals and other options.
section: Firmware
section_order: 4
order: 30
draft: false
---

# Customizing the firmware

The firmware published in the [GitHub releases](https://github.com/agromate-devs/agrosmart/releases)
is built for the **ESP32‑C5** with the default configuration. Build it yourself if you:

- use a different chip (ESP32, ESP32‑S3, ...);
- wired the parts to different GPIOs than the
  [default pins](/docs?article=building_agrosmart);
- use a different sensor, probe or LED strip type, or a strip with a different number of LEDs;
- want to change the check and publish intervals, the pump flow rate or the OTA settings;
- connect to an MQTTS broker with a private CA or a self-signed certificate (see **MQTT security** below);
- want to imrprove firmware

## Building from source

You need <a href="https://docs.espressif.com/projects/esp-idf/en/stable/get-started/index.html" target="_blank">
ESP‑IDF</a>
installed (currently v6.0.1 is officially supported).

1. Clone the firmware:

   ```bash
   git clone https://github.com/agromate-devs/agrosmart.git
   cd agrosmart
   ```

2. Select your chip (in this case ESP32-S3). Skip this step on an ESP32‑C5, the repository is already configured for it:

   ```bash
   idf.py set-target esp32s3
   ```

3. Open the configuration menu and tweak the config or change the pins and options under **Agrosmart configuration**:

   ```bash
   idf.py menuconfig
   ```

4. Build, flash and open the serial monitor (replace the port with yours):

   ```bash
   idf.py build
   idf.py flash monitor
   ```

5. Pair the device with the app, if you haven't done it yet: see [Pairing the Agrosmart](/docs?article=pairing).

## Configuration options

The default pins for each chip are listed in
[Building an Agrosmart](/docs?article=building_agrosmart).

1. Run `idf.py menuconfig` and open **Agrosmart configuration**.
2. These are (almost) all the options available in the menuconfig:

| Configuration                     | Options                                                                                 |
| --------------------------------- | --------------------------------------------------------------------------------------- |
| DHT Configuration                 | Chip type, DHT data GPIO number                                                         |
| Humidifier configuration          | Humidifier control GPIO number, threshold range, check interval                         |
| Water pump/tank configuration     | Flow rate, water pump control GPIO number, GPIO of water level sensor                   |
| Soil moisture probe configuration | Probe type, probe GPIO number, probe power GPIO number (resistive only), check interval |
| LED strip configuration           | Chip type, LED strip control GPIO number, number of LEDs                                |
| Status LED configuration          | Enable status RGB LED support, GPIO of RGB status LED                                   |
| MQTT                              | Custom certificate for MQTTS brokers (see **MQTT security** below)                      |
| OTA Configuration                 | OTA resources base URL(default to Github), check interval, custom certificate           |
| NTP Configuration                 | NTP timeout between sync attempts, maximium retry count, NTP server                     |
| `METRIC_PUBLISH_INTERVAL`         | How often temperature, humidity and soil moisture are read and published to MQTT        |

> [!NOTE]
> Mind the units: `SOIL_MOISTURE_CHECK_INTERVAL_MS` and `HUMIDIFIER_CHECK_INTERVAL_MS` are in
> **milliseconds**, the other intervals in **seconds**. With time‑based irrigation the soil interval
> is not used: the pump runs every _n_ hours set for the plant in the app.

3. Save with `S`, exit with `Q`, then rebuild and flash:

   ```bash
   idf.py build
   idf.py flash monitor
   ```

The values are stored in `sdkconfig`. Without menuconfig, you can also edit the file directly, for
example:

```ini
CONFIG_DHT_GPIO=4
CONFIG_WATER_PUMP_GPIO=12
CONFIG_HUMIDIFIER_GPIO=13
```

> [!TIP]
> `idf.py set-target` regenerates `sdkconfig` from the defaults, so your pins are lost when you
> change chip. To keep them, run `idf.py save-defconfig`: it writes the options that differ from the
> defaults to `sdkconfig.defaults`, which is applied every time `sdkconfig` is regenerated.

When picking new pins:

- the soil probe must use an **ADC1** pin, otherwise the build fails:

| Target              | Allowed GPIOs |
| ------------------- | ------------- |
| ESP32               | 32–39         |
| ESP32‑S2 / ESP32‑S3 | 1–10          |
| ESP32‑C5            | 1–5           |

- avoid the pins used by the flash and PSRAM (GPIO 6–11 on the ESP32, 26–32 on most ESP32‑S3
  modules) and the **strapping pins**, which set the boot mode at reset: check your chip's datasheet;
- input‑only pins (GPIO 34–39 on the ESP32) can only be used for the soil probe;
- avoid the USB (D+/D−) and UART0 TX/RX pins if you use them to flash and monitor the board.

## MQTT security

The same firmware supports encrypted and plain connections. The broker address received during pairing (`MQTT_URL` in
the [configuration of the app](/docs?article=building)) selects which one is used:

- **`mqtts://`**: the connection is encrypted and the broker certificate is verified. The official firmware accepts the
  certificates issued by a public CA, such as Let's Encrypt. For a private CA or a self-signed certificate, build the
  firmware with your own certificate.
- **`mqtt://`**: the connection is **not encrypted**.

> [!WARNING]
> With `mqtt://` the username and **password** of the device, its information (Wi‑Fi name, local IP) and all the messages
> are sent in clear text. Anyone who can read the traffic can connect to the broker as your Agrosmart, and anyone who can
> alter it can send commands to the device. Use it only on a network you trust.

If the certificate of an `mqtts://` broker is not valid, the Agrosmart doesn't connect: there is no fallback to plain
MQTT.

### Using your own certificate

1. Copy the certificate of the CA that signed the broker certificate, in **PEM** format, to `certs/mqtt_ca.pem` in the
   firmware folder. If the broker certificate is self-signed, use the broker certificate itself. Never use the private
   key.
2. In **Agrosmart configuration → MQTT**, enable **Verify MQTTS brokers with a custom certificate**
   (`MQTT_CUSTOM_CERT`).
3. In **Agrosmart configuration → OTA Update**, set `OTA_UPDATE_URL` to your own server: see
   **OTA updates with a custom certificate** below.
4. Build and flash. If the certificate is missing, the build stops with an error.

The host in the broker address must be one of the names in the broker certificate. If you connect through an IP address
that isn't in the certificate, enable `MQTT_SKIP_CN_CHECK`: any certificate signed by your CA is then accepted.

Your certificate replaces the public CAs for the MQTT connection and is part of the firmware: when the CA changes, build
and flash the firmware again.

### OTA updates with a custom certificate

> [!IMPORTANT]
> The official OTA updates don't contain your certificate. With the default `OTA_UPDATE_URL` the Agrosmart replaces your
> firmware with the official one and can't connect to your broker anymore.

`OTA_UPDATE_URL` must point to an HTTP or HTTPS server of yours that serves the firmware as static files. You can use the
Agromate API server, which publishes the files of its `public` folder:

1. Set `OTA_UPDATE_URL` to the address of the server, **with the trailing slash**: for example
   `https://your-server/`. Then choose how the Agrosmart connects to it:
   - `https://` with a certificate issued by a public CA: no other option is needed.
   - `https://` with a private CA or a self-signed certificate: copy the certificate, in **PEM** format, to
     `certs/ota_ca.pem` and enable **Verify the OTA server with a custom certificate** (`OTA_CUSTOM_CERT`). The
     certificate must be valid for the host in `OTA_UPDATE_URL`. `certs/mqtt_ca.pem` is only used for the broker: if the
     CA is the same, copy it to both files.
   - `http://`: enable `UNSAFE_OTA_UPDATE`.
2. Build the firmware and flash it once with the USB cable.
3. For every update, upload these two files to the server, in the `public` folder or, with Docker, in a `server/ota`
   folder next to your `docker-compose.yaml`:
   - `agrosmart.bin`: the firmware, from the `build` folder;
   - `version.txt`: the ELF SHA‑256 of that firmware, which the Agrosmart compares with its own to find the updates.

   `upload_ota_ssh.sh`, in the firmware repository, builds the firmware, generates `version.txt` and uploads both files
   over SFTP to an existing folder:

   ```bash
   ./upload_ota_ssh.sh -u user -i your-server-ip -p /path/to/server/ota -ev 6.1
   ```

4. Only with Docker, after the first upload, bind the two files in the `agromate-server` service and apply the change
   with `docker compose up -d`. The other files in the `public` folder of the container are not affected:

   ```yaml
   agromate-server:
     volumes:
       - ./server/data:/app/data
       - ./server/ota/agrosmart.bin:/app/public/agrosmart.bin:ro
       - ./server/ota/version.txt:/app/public/version.txt:ro
   ```

> [!NOTE]
> The two files must exist before starting the container, otherwise Docker creates two folders with their names.

> [!IMPORTANT]
> With `OTA_CUSTOM_CERT`, every firmware you publish must contain the certificate needed to download the next one. Before
> changing the CA of the server, publish a firmware with both the old and the new certificate in `certs/ota_ca.pem`.

> [!WARNING]
> Over `http://` the firmware is downloaded without verification of the server: MITM attacks are possible! Use it only on
> a network you trust.

## Calibrating the pump

The firmware runs the pump for `60 × water quantity / WATER_PUMP_FLOW_RATE` seconds, so the
amount of water delivered is only correct if the flow rate matches your pump.

Usually the DC pump have the flow rate in the datasheet, if this is not your case, you can use this little workaround:

1. Put the pump outlet into a measuring jug and run it for exactly one minute.
2. Read the amount of water in millilitres.
3. Set that value in **Agrosmart configuration → Water pump configuration → Water pump flow rate**
   and rebuild.
