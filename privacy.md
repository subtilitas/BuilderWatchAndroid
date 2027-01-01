# Privacy policy for the Android app Builder Clock

Publisher: Julian Wingert, in Google Play under the name "UV Software". Contact: [issues](https://github.com/subtilitas/BuilderWatchAndroid/issues).

The app collects no data, stores no personal data and sends no data to the publisher or to anyone else. It has no
permission to use the internet. It has no accounts, no advertising and no usage statistics.

## Permissions

| Permission | Use |
|---|---|
| USB device access | writes the firmware to the clock connected by cable |
| Bluetooth search and connection (Android 12 and newer) | finds a clock and sends it new firmware |
| Location (Android 8 to 11 only) | Android demands it for a Bluetooth search. The app does not read the position |

## Data on the phone

- The app remembers the board last chosen for installation.
- A picture of the clock that is shared or saved is written to the app's cache first.

Uninstalling the app removes both.

## The clock itself

The clock is a separate device. It keeps its settings, including the Wi-Fi password, in its own memory. With Wi-Fi set up,
it asks a time server for the time. With weather switched on, it asks [Open-Meteo.com](https://open-meteo.com/) with the
coordinates of the chosen place, rounded to about 1 km. With a calendar address entered, it fetches that calendar. None of
this goes to the publisher.
