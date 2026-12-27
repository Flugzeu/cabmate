<img src="images/logo.png" width="96" alt="">

# RailoX CabMate

Digital timetable, GSM-R radio, smartphone and lever control for **Train Sim World 7**, **Train Simulator Classic** and **Zusi 3**.

### [Download the installer](https://github.com/Flugzeu/cabmate/releases/latest)

**Videos:** [English](https://github.com/Flugzeu/cabmate/releases/download/v1.69/CabMate-Introduction-EN-v4.mp4) · [Deutsch](https://github.com/Flugzeu/cabmate/releases/download/v1.69/CabMate-Vorstellung-DE-v4.mp4)

![Digital timetable](images/tt.png)

[Install](#install-windows-10-or-11) · [Train Sim World: UE4SS](#train-sim-world-ue4ss-and-the-timetable-mod) · [Instructor desk](#instructor-desk) · [Manuals](#manuals) · [Changelog](CHANGELOG.md) · [Deutsch](#deutsch)

## Install (Windows 10 or 11)
Everything is in one file, also the voices, the timetables and UE4SS. You need no account, no administrator rights and no other download.

**1.** Close Train Sim World, download **RailoX-CabMate-Setup-2.00.exe** and run it.

**2.** Windows may warn about an unknown publisher. Click **More info**, then **Run anyway**.

<img src="images/smartscreen.png" width="720" alt="Windows warning: More info, then Run anyway">

**3.** Click **Next** twice. Keep the suggested folder.

<img src="images/inst1.png" width="400" alt="Welcome page"> <img src="images/inst2.png" width="400" alt="Install location">

**4.** For Train Sim World leave the tick at the timetable mod, then click **Install**. Without Train Sim World leave the box empty.

<img src="images/inst3.png" width="400" alt="Timetable mod page"> <img src="images/inst5.png" width="400" alt="Set up your simulator">

**5.** Click **Finish**. At the first start Windows asks about port 8765: **Yes** if you want CabMate on a tablet, phone or laptop. **Settings**, **Tablet or browser access** then shows three links: timetable, smartphone and instructor desk.

![CabMate after the start](images/main.png)

**6.** Train Sim World only: in Steam, right-click the game, **Properties**, **General**, **Launch Options**: type `-HTTPAPI` and start the game once. The levers and live data need it.

## Train Sim World: UE4SS and the timetable mod
Train Sim World does not hand out the stops and times of a service. A small mod reads them. **[UE4SS](https://github.com/UE4SS-RE/RE-UE4SS)** is the free loader that runs it. Both come with CabMate. They only add files (green), no game file is changed:

<img src="images/folder.png" width="720" alt="Files in the Win64 folder">

- **With the installer:** step 4 above. If the game was not found, click **Browse…**. In Steam you find the folder with a right-click on the game, **Manage**, **Browse local files**.
- **Later, in CabMate:** close the game, then **Settings**, **Train Sim World 7**, **Install**.

![Settings, Train Sim World 7](images/settings-tsw.png)

- **By hand:** copy `dwmapi.dll` and the folder `ue4ss` from `%LOCALAPPDATA%\RailoX CabMate\ue4ss-install` into the folder with `TrainSimWorld.exe`. If you already use UE4SS, copy only `ue4ss\Mods\AxisBridgeTimetable` into your `Mods` folder.

**Check:** start a service from the timetable. The Timetable tab shows its stops and times. If not, `ue4ss\UE4SS.log` in the game folder should have these lines:

<img src="images/uelog.png" width="720" alt="UE4SS.log">

No `UE4SS.log` at all: `dwmapi.dll` is missing or a virus scanner removed it. Install again and allow the file.

**After a game update the game crashes at start, or you want to remove it:** delete `dwmapi.dll` and the folder `ue4ss` from the game folder. Everything else in CabMate keeps working.

## Instructor desk
Call a friend who drives, as Fahrdienstleiter, Betriebszentrale, Zugführer, KiN or Rangierer, and trigger faults on their train. It also works alone. **Instructor**, **I drive: show my key**: the driver gives the key to the friend, who enters it on the same page. You both need version 2.00 or newer.

New to railways? Open **Drehbuch**, choose a train and press **Load**. The events then come by themselves and the desk tells you what to do and say.

**Demo mode:** press the green call button five times quickly. A train drives Köln - Düren - Aachen by itself, no simulator needed. Five more presses end it.

![Instructor desk](images/desk.png)

<img src="images/desk-phone.png" width="400" alt="Smartphone of the Zugführer"> <img src="images/desk-handset.png" width="400" alt="Handset of the Rangierer">

## Updates
CabMate loads a new version by itself in the background. A blue bar says when it is ready: **Restart now** installs it at once, otherwise it is installed when you close CabMate. Your settings stay.

## Manuals
[English](RailoX-CabMate-Manual-EN.pdf) · [Deutsch](RailoX-CabMate-Handbuch-DE.pdf) · [Timetable symbols](AxisBridge-Timetable-Symbols.pdf)

Instructor mode step by step: [English](RailoX-CabMate-Instructor-Mode-EN.pdf) · [Deutsch](RailoX-CabMate-Ausbilder-Modus-DE.pdf) · [Route map](RailoX-CabMate-Route-Map.pdf)

Drehbücher, ready-made scripts for the instructor: [English](Drehb%C3%BCcher/RailoX-CabMate-Scripts-EN.pdf) ([dark](Drehb%C3%BCcher/RailoX-CabMate-Scripts-EN-dark.pdf)) · [Deutsch](Drehb%C3%BCcher/RailoX-CabMate-Drehbuecher-DE.pdf) ([dunkel](Drehb%C3%BCcher/RailoX-CabMate-Drehbuecher-DE-dark.pdf)) · [Buchfahrplan Deutschland](RailoX-CabMate-Buchfahrplan-Deutschland.pdf)

## Deutsch
Digitaler Fahrplan, GSM-R, Smartphone und Hebelsteuerung für Train Sim World 7, Train Simulator Classic und Zusi 3.

1. Train Sim World schließen, [Installer herunterladen](https://github.com/Flugzeu/cabmate/releases/latest) und starten.
2. Warnt Windows: **Weitere Informationen**, dann **Trotzdem ausführen**.
3. Zweimal **Next**. Bei Train Sim World den Haken beim Fahrplan-Mod lassen, dann **Install**. UE4SS und der Mod sind schon dabei.
4. In Steam bei den Startoptionen von Train Sim World `-HTTPAPI` eintragen und das Spiel einmal starten.
5. Auf Deutsch umstellen: **Settings**, **Language**, **Deutsch**.

Alle Schritte mit Bildern, auch UE4SS von Hand, stehen im [Handbuch](RailoX-CabMate-Handbuch-DE.pdf), Kapitel 2 und 4.

## Good to know
For simulation only, not for real railway operation. RailoX CabMate is a fan project and is not connected to Deutsche Bahn, ÖBB, SBB, Dovetail Games or Zusi.
Data and licences: [LICENCES.md](LICENCES.md).
