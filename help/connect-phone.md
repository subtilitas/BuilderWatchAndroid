# Connect a phone

The Android app Builder Clock needs Android 8.0 or newer and a 64-bit processor. It is on
[Google Play](https://play.google.com/store/apps/details?id=de.subtilitas.builderclock). It has run on multiple phones and has written the firmware to four of the five boards: ES3C28P, JC3248W535,
ESP32-S3-Touch-AMOLED-1.43 and ESP32-S3-Touch-LCD-7.

| Way | For | Needs |
|---|---|---|
| [USB cable](#install-over-usb) | first installation | a phone that can act as USB (Universal Serial Bus) host |
| [Bluetooth](#update-over-bluetooth) | new versions | a clock that runs this firmware; not the ESP32-2432S028R |
| [Wi-Fi](#wi-fi-and-the-web-page) | settings from a browser | a 2.4 GHz network |

## Install over USB

1. Connect the board to the phone with a data cable. The app offers to open.
2. Open the tab **Install** and allow access to the device.
3. Choose the board.
4. Choose whether to keep the settings of the display.
5. Start. Leave the cable connected until the app reports the end.

If the board does not answer: hold BOOT, press RESET, release BOOT, and start again.

On the Waveshare ESP32-S3-Touch-LCD-7 use the socket labelled UART.

## Update over Bluetooth

1. On the clock hold the screen to open the menu, then **About**, **Bluetooth update**. The clock shows its name and a
   6-digit code.
2. In the app open **Install**, **Update over Bluetooth**, and allow the search. Up to Android 11, switch location on.
3. Pick the clock and enter the code.
4. Send the image. Keep the clock's page and the app open until the clock restarts.

If the next update cannot pair, remove the clock in the Bluetooth settings of the phone.

## Wi-Fi and the web page

On the clock: menu, **Wi-Fi**, **Choose network**. The password is typed on the clock.

With a phone instead: menu, **Wi-Fi**, **Setup hotspot**. Join the network `Sulphon-Setup` and open `http://192.168.4.1`.

Once the clock is in the network, its web page is at `http://sulphon.local` or at the address shown under **Wi-Fi**.
