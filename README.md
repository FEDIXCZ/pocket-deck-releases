<p align="center">
  <img src="assets/pocket-deck-icon.png" width="128" height="128" alt="Pocket Deck icon">
</p>

<h1 align="center">Pocket Deck</h1>

<p align="center"><b>Turn your phone into a Stream Deck for your Windows PC.</b></p>

Pocket Deck is for people who don't have a Stream Deck or another hardware deck. Your phone shows a grid of keys, and each key runs something on your PC: a sound, a shortcut, an app, volume, media, OBS, a screen clip and more.

Download it from the **[latest release](../../releases/latest)**. Pocket Deck is free, and it needs no account and no cloud. Everything stays on your PC and your network.

> 🇨🇿 Česky je to níže: [Pocket Deck česky](#pocket-deck-česky).

---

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

---

## Pocket Deck česky

**Udělej si z telefonu Stream Deck pro svůj počítač s Windows.**

Pocket Deck je pro ty, kdo nemají Stream Deck ani jiný hardwarový deck. Telefon ukazuje mřížku tlačítek a každé tlačítko spustí něco na PC: zvuk, zkratku, aplikaci, hlasitost, média, OBS, klip obrazovky a další.

Stáhni si ho z **[poslední verze](../../releases/latest)**. Pocket Deck je zdarma a nepotřebuje účet ani cloud. Všechno zůstává na tvém PC a v tvé síti.

### Jak se telefon připojí

| Připojení | Telefony | Poznámka |
| --- | --- | --- |
| **USB kabel** (doporučeno) | Android | Nejstabilnější. Spáruješ jednou a po každém připojení kabelu se připojí sám. Jednou je potřeba zapnout ladění USB. |
| **Wi-Fi** | Android i **iPhone** | Naskenuješ QR kód a telefon schválíš na PC. Telefon a PC musí být ve stejné síti. Když se změní adresa PC, spáruj znovu. |

iPhone se může připojit jen přes Wi-Fi.

### Jak začít

1. Stáhni `PocketDeck-Setup.exe` z [poslední verze](../../releases/latest) a spusť ho. Potřebuješ Windows 10 nebo 11 (64bit). Windows může nejdřív zobrazit varování, viz [Varování Windows](#varování-windows).
2. Připoj telefon:
   - **USB kabel:** jednou zapni ladění USB (Nastavení › O telefonu › 7× klepni na *Číslo sestavení*, pak Možnosti pro vývojáře › *Ladění USB*). Připoj telefon a povol PC. Pocket Deck otevře deck v telefonu sám.
   - **Wi-Fi:** v Pocket Decku otevři Nastavení › Telefon › *Spárovat telefon*, naskenuj QR kód fotoaparátem telefonu a schval ho na PC.
3. V telefonu klepni v menu ozubeného kolečka na *Přidat na plochu*. Pocket Deck se pak otevírá jako aplikace, na celou obrazovku a na šířku.
4. Na PC vyber tlačítko a v seznamu **Akce** vpravo mu přiřaď akci. Telefon se hned aktualizuje.

### Varování Windows

Když `PocketDeck-Setup.exe` spustíš poprvé, Windows může zobrazit **„Systém Windows ochránil váš počítač“**. To je Microsoft Defender SmartScreen. Neznamená to, že našel virus.

Pocket Deck je malý hobby projekt a **není podepsaný placeným certifikátem pro podpis kódu**. Windows nezná vydavatele a aplikace má zatím málo stažení, proto u takového programu vždy varuje.

Pro spuštění klikni na **Další informace** a pak na **Přesto spustit**.

Pocket Deck stahuj jen z [Releases](../../releases) tohoto repozitáře. Odsud přicházejí i aktualizace Pocket Decku a každá se před instalací ověří podle SHA-256.

### Co tlačítko umí

- **Zvuky**: přehraj zvukový soubor nebo náhodný zvuk ze složky. Klepnutím na hrající tlačítko zvuk zastavíš. Soundboard se skupinami a hlasitostí pro každý klip.
- **Hlasitost a média**: hlasitost nahoru a dolů, ztlumení, mikrofon, přehrát/pozastavit, další a předchozí skladba. Tažením tlačítka nahoru nebo dolů v telefonu měníš hlasitost.
- **Aplikace a soubory**: otevři aplikaci, soubor nebo web, nebo spusť hru ze Steamu.
- **Klávesnice**: pošli klávesovou zkratku nebo napiš text.
- **Záznam obrazovky**: jedním tlačítkem ulož posledních pár sekund obrazovky jako klip.
- **Živé informace**: hodiny, odpočet, Pomodoro, počítadlo, výkon PC a co právě hraje.
- **Doplňky**: ovládání OBS a Voicemeeter.
- **Stránky a složky**: 6, 9 nebo 12 tlačítek na stránku, víc stránek, složky, ikony, barvy a tapety.

### Na PC

- Pocket Deck běží v liště (*Zobrazit skryté ikony*) a může se spouštět s Windows.
- **Globální zkratky** fungují z jakékoli aplikace: zobrazit Pocket Deck, zastavit všechny zvuky, uložit klip, přepnout stránku nebo stisknout tlačítko.
- Světlý i tmavý vzhled, v **angličtině** i **češtině**.
- Aktualizace se stahují na pozadí a nainstalují se, když Pocket Deck nepoužíváš.

### Něco nefunguje?

Otevři Nastavení › **Nápověda a diagnostika** › *Uložit report…*. Report je zip s krátkým logem. Tajné odkazy, párovací klíče a tvé uživatelské jméno se odstraní ještě před zápisem. Nic se neodesílá samo: sám se rozhodneš, jestli ho pošleš.

### Soukromí

Pocket Deck funguje jen na tvém PC a v tvé místní síti. Nemá účet, cloud ani sledování. Jediné spojení s internetem je kontrola aktualizací, která míří do tohoto repozitáře.
