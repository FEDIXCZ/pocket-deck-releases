<p align="center">
  <img src="assets/pocket-deck-icon.png" width="128" height="128" alt="Pocket Deck icon">
</p>

<h1 align="center">Pocket Deck</h1>

<p align="center"><b>Turn your phone into a Stream Deck for your Windows PC.</b></p>

Pocket Deck is for people who don't have a Stream Deck or another hardware deck. Your phone shows a grid of keys, and each key runs something on your PC: a sound, a shortcut, an app, volume, media, OBS, a screen clip and more.

Download it from the **[latest release](../../releases/latest)**. Pocket Deck is free, and it needs no account and no cloud. Everything stays on your PC and your network.


## How the phone connects

| Connection | Phones | Notes |
| --- | --- | --- |
| **USB cable** (recommended) | Android | The most stable. Pair once and it reconnects by itself every time you plug in. It needs USB debugging turned on once. |
| **Wi-Fi** | Android and **iPhone** | Scan a QR code and approve the phone on the PC. The phone and the PC must be on the same network. If the PC's address changes, pair again. |

An iPhone can only connect over Wi-Fi.

## Get started

1. Download `PocketDeck-Setup.exe` from the [latest release](../../releases/latest) and run it. Windows 10 or 11 (64-bit) is required. Windows may show a warning first; see [Windows warning](#windows-warning).
2. Connect your phone:
   - **USB cable:** turn on USB debugging once (Settings › About phone › tap *Build number* 7 times, then Developer options › *USB debugging*). Plug the phone in and allow the PC. Pocket Deck opens the deck on the phone by itself.
   - **Wi-Fi:** in Pocket Deck go to Settings › Phone › *Pair a phone*, scan the QR code with the phone's camera and approve it on the PC.
3. On the phone, tap *Add to Home screen* in the gear menu. Pocket Deck then opens like an app, full screen and in landscape.
4. On the PC, pick a key and choose an action from the **Actions** list on the right. The phone updates at once.

## Windows warning

When you run `PocketDeck-Setup.exe` for the first time, Windows may show **"Windows protected your PC"**. This is Microsoft Defender SmartScreen. It does not mean a virus was found.

Pocket Deck is a small hobby project and is **not signed with a paid code-signing certificate**. Windows does not know the publisher, and the app has few downloads yet, so it warns about any such program.

To run it, click **More info** and then **Run anyway**.

Download Pocket Deck only from the [Releases](../../releases) of this repository. Pocket Deck's own updates come from here too, and each update is checked against its SHA-256 before it is installed.

## What a key can do

- **Sounds**: play a sound file or a random sound from a folder. Tap a playing key to stop it. A soundboard with groups and volume per clip.
- **Volume and media**: volume up and down, mute, the microphone, play/pause, next and previous track. Drag a key up or down on the phone to change the volume.
- **Apps and files**: open an app, a file or a website, or start a Steam game.
- **Keyboard**: send a keyboard shortcut or type text.
- **Screen replay**: save the last seconds of your screen as a clip with one key.
- **Live info**: clock, countdown, Pomodoro, counter, PC stats and what is playing right now.
- **Add-ons**: OBS and Voicemeeter controls.
- **Pages and folders**: 6, 9 or 12 keys per page, several pages, folders, icons, colours and wallpapers.

## On the PC

- Pocket Deck runs in the tray (*Show hidden icons*) and can start with Windows.
- **Global shortcuts** work from any app: show Pocket Deck, stop all sounds, save a clip, change pages or press a key.
- Light and dark themes, in **English** and **Czech**.
- Updates download in the background and install when you are not using Pocket Deck.

## Something doesn't work?

Open Settings › **Help and diagnostics** › *Save report…*. The report is a zip with a short log. Secret links, pairing keys and your user name are removed before anything is written. Nothing is sent automatically: you choose whether to share it.

## Privacy

Pocket Deck works only on your PC and your local network. It has no account, no cloud and no tracking. The only internet connection it makes is the update check, which goes to this repository.

