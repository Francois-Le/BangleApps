# Retro Watch

A clock face for Bangle.js 2.

## Features

* Time (24h), ISO week number, day of the year and a bar showing how much of the day has passed.
* Day of week, day of the month, month (3 letters) and battery level.
* Seconds dial (updated every second), inspired by the Seiko MGS5 watch.
* Status plate in the centre of the dial: LINK (Bluetooth disconnected), LOCK (locked).
* The last text messages as three cards, one per conversation: app icon, age of the newest message (now, 4m, 2h, 3d), sender and the start of the last message.
  WhatsApp counts such as (2 messages) are ignored. A WhatsApp group chat (Family: Bob) is one line (Family).
* Weather: an icon for today's weather (sun, clouds, rain, snow, storm, fog), "feels like" temperature, sun position between sunrise and sunset (with the times; at night a moon between sunset and the next sunrise),
  wind speed (km/h) and direction, and a graph of the chance of rain and the temperature (with the high and low) for the next 24 hours.
  The weather comes from Gadgetbridge through the Weather app. For the rain graph, set
  Settings -> Apps -> Weather -> Data type to "forecast". Gadgetbridge needs a weather provider app
  on the phone (for example Breezy Weather).

## Screens and controls

Press the button to go to the next screen (clock -> music -> touchpad -> clock).
Double press the button to open the launcher.

1. **Clock** (default): tap the message cards to open the messages app.
2. **Music**: the current song (kept across restarts) and buttons for previous, play/pause,
   next, volume down and volume up. The volume shows when Gadgetbridge sends it.
3. **Touchpad**: use the watch as a Bluetooth mouse for the phone. Drag to move the pointer,
   tap to click, long touch for a right click, drag in the right strip to scroll.
   Setup once: Settings -> Bluetooth -> HID -> "Kbrd & Mouse", then pair the watch as a
   Bluetooth device in the phone's Bluetooth settings.
   The two lines at the bottom show the mouse status in plain words: MOUSE OK with the number of
   reports sent, or the problem and what to do (red), e.g. MOUSE OFF / REBOOT THE WATCH,
   PHONE NOT PAIRED / PAIR IN PHONE BT, PHONE NOT USING MOUSE / RE-PAIR IN PHONE BT.

The music and touchpad screens also show the time.

On the music and touchpad screens the watch stays unlocked for at least 60 seconds without touches.

## Files

* `app.js`: the clock face.
* `app-icon.js`, `app.png`: launcher and App Loader icons.

## Development

The seconds dial and the 60 pointer images are pre-rendered into `dial.bin` so the watch
doesn't compute them at startup. After changing the dial, run `node tools/make-dial.js`.
