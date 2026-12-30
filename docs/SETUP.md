# Setting up PebbleKey for Volvo, step by step

This guide takes you from nothing to locking your car from your wrist. It takes about five
minutes and needs only your phone and your watch.

You need:

- a Pebble watch, paired with the Pebble app on your phone
- a Volvo with remote services, and the Volvo ID (email and password) you use in the Volvo
  Cars app

If you would rather use your own Volvo developer keys than sign in through the PebbleKey
sign-in service, follow [the own-keys route](../README.md#set-up-your-own-volvo-keys) instead.

## 1. Install PebbleKey on the watch

On your phone, open
[PebbleKey for Volvo in the Pebble Appstore](https://apps.repebble.com/17029805a6d84b6295f32a36)
and install it from there. The Pebble app installs it on your watch and keeps it up to date.

Without the store: download
[PebbleKey.pbw](https://github.com/alarmatwork/PebbleKey/raw/main/dist/PebbleKey.pbw) and open
the downloaded file with the Pebble app. That copy does not update itself.

The Pebble app asks you to allow two things for PebbleKey:

- **Internet access**, to reach Volvo and the sign-in service
- **Location**, used only to check that you are near the car before unlocking

## 2. Open PebbleKey on the watch

Find PebbleKey in the watch's app menu (the name is shortened there) and open it. Until it is set up, the badge is grey.

<img src="setup-watch-start.png" alt="PebbleKey on the watch before setup: a grey padlock badge" width="200">

**Leave it open** for the following steps. The watch receives the finished sign-in only while
PebbleKey is on screen.

## 3. Tap "Sign in with Volvo" in the Pebble app

In the Pebble app on your phone, find PebbleKey among your apps and open its **settings**. Tap
**Sign in with Volvo**. The Pebble app asks whether to open the link; say yes, and your browser
opens.

<img src="setup-settings.png" alt="PebbleKey's settings page with the Sign in with Volvo button" width="300">

## 4. Continue to Volvo

The browser shows PebbleKey's sign-in page. Tap **Continue to Volvo**.

<img src="setup-continue.png" alt="The sign-in page with the Continue to Volvo button" width="300">

## 5. Sign in with your Volvo ID

You are now on Volvo's own page, at `volvocars.com`. Your password goes only to Volvo.

1. Enter your Volvo ID email and password.
2. Tick **Remember me**. Without it the watch is signed out again within hours.
3. Approve the access PebbleKey asks for: locking and unlocking, climate, and reading the car's
   lock state, battery level, charging and position.

## 6. Finish in the Pebble app

Back on PebbleKey's page, tap **Finish in the Pebble app**. If your Volvo ID has several cars,
there is one button per car: tap the one you want on the watch.

<img src="setup-finish.png" alt="The Signed in page with the Finish in the Pebble app button" width="300">

The watch buzzes and shows "Setup saved". The Pebble app comes to the front, still showing
PebbleKey's settings; it shows nothing new, so look at the watch.

**If the watch stays quiet:** the Pebble app passes the sign-in on only while PebbleKey is open
on the watch. Open PebbleKey on the watch, switch back to the browser page and tap the button
again.

**If that does not help either:** tap **Copy code** further down that page, go back to
PebbleKey's settings in the Pebble app, paste the code into **Setup code** and save. The code
works once and is as sensitive as a password, so do not share it.

## 7. Done

A moment later the watch shows your car: a green badge when it is locked, an orange one when it
is unlocked, and the battery level.

<img src="screenshot.png" alt="PebbleKey showing a locked car with 78% battery" width="200">

Every action needs a **hold** of about a second, so that a bump cannot unlock your car:

| Button | Action |
| --- | --- |
| Hold UP | Lock or unlock, whichever the car is not |
| Hold SELECT (middle) | Climate on or off |
| Hold DOWN | More: Car info, Find car, and whatever else your login may do |

Before UP does anything, PebbleKey asks the car whether it is locked. So with your hands full of
shopping, one hold of UP locks the car.

A short press only reminds you to hold the button longer.

If your phone is more than 200 m from the car when you unlock, the watch tells you how far away
the car is and waits for a second hold of UP. You can change that distance, or switch the check
off, in PebbleKey's settings.

<img src="screenshot-away.png" alt="The watch asking for a second hold because the car is 2.3 km away" width="200">

## 8. Optional: open it with one long press

Quick Launch opens PebbleKey when you hold a button on the watchface, so you do not have to go
through the app menu.

In the Pebble app on your phone, open **Settings > Watch > Quick Launch**, pick the button you
want and choose PebbleKey. The same setting is on the watch itself, under
**Settings > Quick Launch**.

Holding that button only opens PebbleKey. Nothing is sent to the car until you release it and
hold UP, SELECT or DOWN.

## Later on

- **"Login expired, sign in again":** Volvo ends a sign-in after 6 months at the most, or 90
  days after PebbleKey was last opened. Repeat steps 2 to 6.
- **Signed out again within an hour:** "Remember me" was probably not ticked; the sign-in page
  warns when Volvo gives a short sign-in. Sign out of Volvo in the browser (or use "sign in to
  another account" on Volvo's page) so the box shows again, then repeat steps 2 to 6 and tick it.
  In some regions, the Americas among them, Volvo gives a shorter sign-in even with the box
  ticked.
- **Signed out at random although "Remember me" was ticked:** the phone missed the answer to a
  login renewal and kept a token Volvo had already replaced. With Sign in with Volvo, the
  sign-in service now recovers from that by itself. If it still happens, sign in again and
  report it.
- **A different car, or a new phone:** repeat steps 2 to 6.
- **Stop using PebbleKey:** remove it in the Pebble app. The sign-in it held ends by itself,
  at the latest 90 days after it was last used.

More on what the messages on the watch mean is in the
[README](../README.md#messages-on-the-watch).
