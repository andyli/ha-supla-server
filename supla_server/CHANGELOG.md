# Changelog

## 0.3.2

- The app has its own AppArmor profile, which confines each of its services to what it needs. SUPLA Cloud's web UI and supla-server can't start other programs, and can't read the app's options or the MQTT password. See "AppArmor" in the documentation.

## 0.3.1

- SUPLA Cloud 26.11.02 (from 26.11.01). It fixes the database upgrade to 26.11, which could fail when two OAuth apps had the same public client ID. If 0.3.0 failed to start after the update for that reason, 0.3.1 finishes the upgrade.
- The app leaves Home Assistant's watchdog checks out of its log. Every 2 minutes the watchdog checks that port 2016 is open, and supla-server logged each check as a connection and a `SECURITY: supla-port-abuse reason=tls_handshake_failed` warning from `172.30.32.2`, the Supervisor.

## 0.3.0

- SUPLA Cloud 26.11.01 and supla-server and supla-scheduler 26.11.01 (from 26.05.01 and 26.05). New: smoke, carbon monoxide and gas sensors, battery state of channels, feedback for device configuration that waits for a device to come online, warnings about conflicting channel changes, and security fixes. The first start upgrades the database, so to be able to go back to 0.2.0, back up the app when you update.
- SUPLA Cloud no longer fetches energy prices every 5 minutes or refreshes OpenWeather channels on servers not registered with SUPLA, such as this one. Neither worked here before either: SUPLA refused them. "Internet access" in the documentation is updated for 26.11.01.

## 0.2.0

- The app blocks its own Internet access: it can only reach your local network. New option `internet_access` turns the block off. See "Internet access" in the documentation for what the app contacts and what the block costs.
- The app now needs the `NET_ADMIN` privilege, to install the firewall rule for the block.
- While the block is on, the app leaves the errors it causes out of its log: the refused requests that supla-server and SUPLA Cloud make to SUPLA's servers every few minutes.

## 0.1.3

- The image is now one multi-arch image, `ghcr.io/andyli/supla_server`, for both amd64 and aarch64. Nothing else changed.

## 0.1.2

- Installs and updates download a pre-built image from GitHub Container Registry instead of compiling SUPLA on the device.

## 0.1.1

- The web UI is on port 4433 by default instead of 443. Installed apps keep their port.
- `host_address` no longer needs the port: the app adds the web UI's port itself. An address with a port still works.
- The port settings warn that devices and the SUPLA apps always use 2016 and 2015.

## 0.1.0

- First version: SUPLA Cloud 26.05.01, supla-server and supla-scheduler 26.05, MariaDB 11.8 (Debian trixie).
