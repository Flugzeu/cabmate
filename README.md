<p align="center"><img src="images/logo.png" width="110" alt=""></p>
<h1 align="center">RailoX CabMate</h1>
<p align="center">Your cab, next to the simulator: digital timetable, GSM-R radio, written orders, levers, and a friend in the signal box.<br>
For <b>Train Sim World 7</b>, <b>Train Simulator Classic</b> and <b>Zusi 3</b> on Windows.</p>
<p align="center"><b><a href="https://github.com/Flugzeu/cabmate/releases/latest">Download the installer</a></b> · <a href="RailoX-CabMate-Installation-EN.pdf">Installation guide</a> · <a href="RailoX-CabMate-Manual-EN.pdf">Manual</a> · <a href="CHANGELOG.md">What is new</a> · <a href="#deutsch">Deutsch</a></p>
<p align="center">Videos: <a href="https://github.com/Flugzeu/cabmate/releases/download/v1.69/CabMate-Introduction-EN-v4.mp4">English</a> · <a href="https://github.com/Flugzeu/cabmate/releases/download/v1.69/CabMate-Vorstellung-DE-v4.mp4">Deutsch</a></p>

![The digital timetable](images/timetable.jpg)

## Contents
1. [What CabMate does](#what-cabmate-does)
2. [Install](#install)
3. [Train Sim World: launch option, UE4SS and the mod](#train-sim-world-launch-option-ue4ss-and-the-mod)
4. [The digital timetable](#the-digital-timetable)
5. [La: slow sections](#la-slow-sections)
6. [Befehle: written orders](#befehle-written-orders)
7. [The GSM-R radio](#the-gsm-r-radio)
8. [Things that happen on the way](#things-that-happen-on-the-way)
9. [The remote instructor](#the-remote-instructor)
10. [Austria and Switzerland](#austria-and-switzerland)
11. [Tablet, phone and laptop](#tablet-phone-and-laptop)
12. [Levers, map, announcements, documents](#levers-map-announcements-documents)
13. [Routes](#routes)
14. [All documents](#all-documents)
15. [Questions](#questions)

## What CabMate does
| | |
|---|---|
| **Timetable** | Kilometres, signals, speeds, stops and times of your train, moving along with it, in the style of the tablets that drivers use |
| **La** | Temporary slow sections in the timetable and as boards along the line |
| **Befehle** | Digital written orders: fetch, read, acknowledge |
| **GSM-R radio** | Two radio types to choose from, with calls you can hear: signaller, operations centre, guard, shunter |
| **Events** | Brake faults, signals at halt, ill passengers, fire alarm, emergency stop and more, each with the right procedure |
| **Remote instructor** | A friend sits at the signaller desk, calls you and triggers the events. Or do it alone |
| **Scripts** | Ready-made drives with a story. The events come by themselves |
| **Levers** | The Saitek throttle quadrant, or another controller, drives the locomotive |
| **Three railways** | Germany (DB), Austria (ÖBB) and Switzerland (SBB) |
| **Any screen** | On the PC, and in the browser of a tablet, phone or laptop |

The program can be set to English or German. The voices speak German, as on the real railway; in English a bubble shows the translation.

![The main window](images/app.jpg)

## Install
Everything is in one file: the program, the voices, the timetables, UE4SS and the mod. You need Windows 10 or 11, no account, no administrator rights and no other download. The [installation guide](RailoX-CabMate-Installation-EN.pdf) (12 pages) shows every step, and also what to do if something does not work.

**1.** Close Train Sim World. Download **RailoX-CabMate-Setup-2.10.exe** from the [latest release](https://github.com/Flugzeu/cabmate/releases/latest) and start it.

**2.** Windows may warn about an unknown publisher, because the installer has no paid signature. Click **More info**, then **Run anyway**.

<img src="images/smartscreen.png" width="720" alt="Windows warning: More info, then Run anyway">

**3.** Click **Next** twice. It is best to keep the suggested folder.

<img src="images/inst1.png" width="400" alt="Welcome page"> <img src="images/inst2.png" width="400" alt="Install location">

**4.** With Train Sim World, leave the box ticked: that installs the timetable mod. Without it the box stays empty. Click **Install**, then **Next** and **Finish**.

<img src="images/inst3.png" width="400" alt="Timetable mod page"> <img src="images/inst4.png" width="400" alt="What is left to do">

**5.** At the first start Windows asks once about port 8765. Click **Yes** if you want CabMate on a tablet, phone or laptop.

**What is left to do for your sim**

| Sim | What to do |
|---|---|
| Train Sim World 7 | Enter the launch option `-HTTPAPI`, see below |
| Train Simulator Classic | Nothing |
| Zusi 3 | The TCP server has to run: **Network** window, port 1436 |

**Updates:** CabMate finds new versions by itself, loads them in the background and installs them when you close it. A blue bar offers **Restart now** if you do not want to wait. Your settings stay.

## Train Sim World: launch option, UE4SS and the mod
### The launch option
Train Sim World only talks to other programs when it is started with `-HTTPAPI`. In Steam: right click on the game, **Properties**, **General**, **Launch Options**. Type `-HTTPAPI`, then start the game once.

<img src="images/steam.png" width="640" alt="Steam: Launch Options">

### The timetable mod
The game does not give out the stops and times of a service. A small mod reads them. **[UE4SS](https://github.com/UE4SS-RE/RE-UE4SS)** is the free loader that lets the game run such a mod. Both come with CabMate, and the installer puts them in place. They only add files (green); no file of the game is changed:

<img src="images/folder.png" width="720" alt="Files in the Win64 folder">

You can change it at any time in CabMate: **Settings**, **Train Sim World 7**.

![Settings, Train Sim World 7](images/settings-tsw.png)

| Button | What it does |
|---|---|
| **Install** / **Install again** | Puts UE4SS and the mod into the game |
| **Switch off** | Puts the mod aside, for example when the game crashes after an update. Your other mods stay |
| **Switch on** | Brings it back |

Restart the game after each change. There are no .bat files any more.

**Does it work?** Start a service from the timetable: the stops and times appear in CabMate. If not, `ue4ss\UE4SS.log` in the game folder should have these lines:

<img src="images/uelog.png" width="720" alt="UE4SS.log">

If there is no `UE4SS.log`, a virus scanner may have removed `dwmapi.dll`. Install again and allow the file.

## The digital timetable
![Brake sheet beside the timetable](images/timetable-brake.jpg)

- The **blue row** is your place. It moves with the train and counts the kilometres and tenths.
- From left to right: line speed, kilometre, track line, name and symbols, arrival, departure.
- The left side holds **La**, **brake sheet**, **report** (your delays), **checklist** and **order**.
- At the bottom: the speed that applies now when its row is not on the page any more, the delay, and the clock.
- When the operations centre tells you about a slow train ahead, a field left of the clock says **Rollen** (coast) or **Beharren** (hold the speed) and up to which speed. It goes away at the station that was named.

<img src="images/coast.png" width="760" alt="Coast up to 80 km/h, left of the clock">

- Tap a station for its card, tap the pencil to write on the page, and tap the diamond to put the train where it really is.
- **Dark** and **light**:

<img src="images/timetable-light.jpg" width="620" alt="The light timetable">

The timetable comes from the game itself (Train Sim World with the mod, Zusi 3) or from the lines that are included. What each symbol means is explained in the [Buchfahrplan for Germany](RailoX-CabMate-Buchfahrplan-Deutschland.pdf) and in chapter 6 of the [manual](RailoX-CabMate-Manual-EN.pdf).

## La: slow sections
**La** is the list of temporary slow sections (*Langsamfahrstellen*). A drive can bring its own, the instructor can place one, or CabMate deals out random ones. How many is set in **Settings**, **Timetable**.

1. The section stands in the timetable with its kilometres, speed and reason.
2. Before it, the board with the speed appears (8 means 80 km/h), then **A** where it begins and **E** where it ends.
3. Keep to the speed until the whole train is past the **E**.

![La boards: 8, A, E](images/la-boards.jpg)

## Befehle: written orders
Some things may not simply be said on the radio: passing a signal at halt, running on sight, a slow section that is not in the La. For these the signaller writes a **Befehl**. In CabMate it is digital.

1. The signaller calls and says that an order is waiting. Stop the train.
2. Open **Order**, enter the train number and fetch it.
3. Read it, mark each part as read and acknowledge it. The signaller sees that you did.

<img src="images/befehl.jpg" width="620" alt="Fetching a Befehl">

## The GSM-R radio
Log the train in with its number and take part in the calls. You can choose between the **MESA 23** and the **TRS 6000**, each with its own keys and icons.

<img src="images/radio-mesa.jpg" width="430" alt="MESA 23"> <img src="images/radio-trs.jpg" width="430" alt="TRS 6000">

- Call the signaller, the operations centre, the guard or the traction control centre, or be called.
- Report a forced braking, a fault or a late departure by picking the sentence; the answer comes by voice.
- Every caller has a voice of their own. The voices are made on your PC, without internet.
- **Changing ends:** with two drivers, hand the train over to the other cab with everything that has to be said.

![Handing over the cab](images/cab-change.jpg)

The **smartphone** page is the phone of the guard and the customer attendant: departure, passengers, wheelchair, police.

## Things that happen on the way
| Event | What the driver has to do |
|---|---|
| Forced braking 500, 1000 or 2000 Hz | Stop, find the reason, report to the signaller |
| Signal at halt | Stop at the signal and call |
| Hot axle, sticking brake | Stop at the named place, examine the train and report |
| Emergency brake, fire alarm | Stop at a suitable place, clear it with the guard |
| Passenger ill, police, wheelchair | Arrange it with the guard and the signaller |
| Emergency stop order | Stop at once. Is it for this train at all? |
| Slow train ahead | Coast or hold the speed |

They come from the instructor, from a script, or by chance: **Instructor** has a slider for each kind. The **helper mode** adds a yellow tab that says what to do, step by step.

## The remote instructor
One drives, the other sits in the signal box. The instructor calls the driver, sends orders and lets things happen. Both need CabMate and internet, nothing else: no port, no router settings, no account.

![The signaller desk during a call](images/desk.jpg)

### Connect in four steps
1. **Driver:** open **Instructor**, click **I drive: show my key**, and copy the key.
2. Send the key to your friend, for example by chat.
3. **Instructor:** open **Instructor** in their CabMate, paste the key and click **Connect**.
4. **Driver:** allow it. The desk then opens with your timetable and position, and the first call can come.

The key works once. Everything goes through the free server [ntfy.sh](https://ntfy.sh) and is encrypted with the key: the server sees both internet addresses, but not the content. Both sides need version 2.03 or newer. It also works **alone**: **Open the instructor desk** acts on your own drive, on the same PC, a second screen, or a laptop next to you.

### The pages of the desk
| | |
|---|---|
| <img src="images/desk-call.jpg" width="430"> | **Call.** Choose who you are: signaller, operations centre, pointsman, operator control or shunter. Then call the train. On the right you pick what to say; CabMate suggests the answers that fit, and you can write your own text. |
| <img src="images/desk-faults.jpg" width="430"> | **Disruptions.** One click and it happens on the train: forced braking, signal at halt, hot axle, sticking brake, emergency brake, fire alarm, La, ill passenger, emergency call, wheelchair, police. |
| <img src="images/desk-stop.jpg" width="430"> | **Emergency stop.** With an order, without one, for another section, for another train, or only a test. The driver has to work out whether it is meant for them. |
| <img src="images/desk-order.jpg" width="430"> | **Order.** Write a digital Befehl: run slowly, run on sight, pass a signal, protect a level crossing, use the opposite track. The driver gives the location, you confirm it. |
| <img src="images/desk-sms.jpg" width="430"> | **SMS.** Short messages to the radio: track change, departure delayed, connection waits. |
| <img src="images/desk-script.jpg" width="430"> | **Script.** 249 ready-made drives for 67 German and 6 Austrian routes. Search or choose the route, then the train, and press Load. The events come by themselves at the right place, and the page tells you what to do and say. Without a friend, press Drive alone: CabMate then plays everyone else. |

### Schematic and map
The upper part of **Main** shows the line as in a signal box, with tracks, signals and the train. Right click on the line or on a signal (on a tablet, hold it) to prepare something for the moment the train gets there: a fault, a call, an SMS or an emergency stop.

![Right click on the line](images/desk-events.jpg)

Pictures of the lines are included. You can edit one with any drawing program: save it under the same name in `schematics\edited`, and CabMate shows yours.

### On board and on the ground
The instructor can also be the **guard** or **customer attendant** with a smartphone, or the **shunter** with a handset.

<img src="images/desk-phone.jpg" width="300" alt="Smartphone of the guard"> <img src="images/desk-handset.jpg" width="250" alt="Handset of the shunter">

### New to railways? Start with a script
Open **Script**, choose the route and a train, and press **Load**. There are at least three scripts for every German route, in both directions. The [scripts](#all-documents) are also there to read. They only use faults that can happen by themselves, so nobody has to make a mistake for the story to work.

**Try it without a simulator:** press the green call button five times quickly. A train then drives from Köln to Aachen by itself. Five more presses end it.

The complete guide, with tips for a good evening: [Instructor mode](RailoX-CabMate-Instructor-Mode-EN.pdf).

## Austria and Switzerland
| | Germany | Austria | Switzerland |
|---|---|---|---|
| Timetable in the style of the railway | yes | yes | yes |
| La | yes | yes | yes |
| Digital orders | yes | yes | no |
| Instructor desk | yes | yes | no |
| Schematic of the line | finished picture for 70 routes | finished picture for 7 routes | finished picture for 2 routes |
| Scripts | 233 for 67 routes | 16 for 6 routes | no |

<img src="images/oebb.jpg" width="430" alt="ÖBB timetable with La"> <img src="images/sbb.jpg" width="430" alt="SBB timetable">

**Why are there no orders and no instructor mode for Switzerland?** Swiss orders have forms, wording and rules of their own. We do not have a reliable source for them. A German order with Swiss names would look right and be wrong, so CabMate leaves them out. The Swiss timetable, La and announcements work as usual.

## Tablet, phone and laptop
**Settings**, **Tablet or browser access** shows a link for each device: timetable, smartphone and instructor desk. Open it in the browser; nothing has to be installed. On an iPad, **Add to Home Screen** gives full screen. Both devices have to be in the same Wi-Fi. Without a router, use the Windows hotspot; CabMate has a button for it.

![Settings for tablet and browser](images/settings-tablet.png)

Press **Digital timetable** at the top left of the timetable page five times quickly for a demo without a sim.

## Levers, map, announcements, documents
- **Levers:** made for the Saitek Pro Flight Throttle Quadrant; other controllers work too. Separate or combined throttle and brake, detents, and any control of the locomotive on any lever. Each lever can be switched off, or all of them at once.
- **Map:** your line with stations, signals and the train.
- **Announcements:** by voice from the timetable or from your own sound files. **Trigger external** presses a key at the right moment for announcements of the game, with or without the welcome after the start.
- **Documents:** your own PDF files beside the timetable, also as a timetable that follows the train.

<img src="images/map.jpg" width="430" alt="Map"> <img src="images/announcements.jpg" width="430" alt="Announcements">

## Routes
The lines that are included, with their trains and diversions: [route map](RailoX-CabMate-Route-Map.pdf).

![Routes](images/network.jpg)

## All documents
| Document | English | Deutsch |
|---|---|---|
| Installation, step by step | [PDF](RailoX-CabMate-Installation-EN.pdf) | [PDF](RailoX-CabMate-Installation-DE.pdf) |
| Manual | [PDF](RailoX-CabMate-Manual-EN.pdf) | [PDF](RailoX-CabMate-Handbuch-DE.pdf) |
| Instructor mode | [PDF](RailoX-CabMate-Instructor-Mode-EN.pdf) | [PDF](RailoX-CabMate-Ausbilder-Modus-DE.pdf) |
| Scripts (Drehbücher) | [light](Drehb%C3%BCcher/RailoX-CabMate-Scripts-EN.pdf) · [dark](Drehb%C3%BCcher/RailoX-CabMate-Scripts-EN-dark.pdf) | [hell](Drehb%C3%BCcher/RailoX-CabMate-Drehbuecher-DE.pdf) · [dunkel](Drehb%C3%BCcher/RailoX-CabMate-Drehbuecher-DE-dark.pdf) |
| Buchfahrplan for Germany | | [PDF](RailoX-CabMate-Buchfahrplan-Deutschland.pdf) |
| Route map | [PDF](RailoX-CabMate-Route-Map.pdf) | |
| Sources of the timetables | [PDF](RailoX-CabMate-Timetable-Sources.pdf) | |

They are also in the folder `docs` of your installation.

## Questions
| Question | Answer |
|---|---|
| The levers do nothing in Train Sim World | The launch option `-HTTPAPI` is missing, or another sim is chosen at the top |
| No stops from Train Sim World | **Settings**, **Train Sim World 7**, **Install again**, then restart the game |
| The game crashes after an update | **Switch off** the mod. If that is not enough, delete `dwmapi.dll` from the folder with `TrainSimWorld.exe` |
| The tablet does not find the PC | Same Wi-Fi, restart CabMate and answer Windows with **Yes**, or use the hotspot |
| Can I use it without levers? | Yes. Timetable, radio and instructor desk do not need them |
| What does it cost? | Nothing |

Something else? Open an [issue](https://github.com/Flugzeu/cabmate/issues) and say which version and which sim you use.

## Deutsch
CabMate ist dein Führerstand neben dem Simulator: Digitaler Fahrplan, GSM-R, digitale Befehle, La, Hebelsteuerung und ein Freund im Stellwerk, für Train Sim World 7, Train Simulator Classic und Zusi 3.

1. Train Sim World schließen, den [Installer herunterladen](https://github.com/Flugzeu/cabmate/releases/latest) und starten.
2. Warnt Windows: **Weitere Informationen**, dann **Trotzdem ausführen**.
3. Zweimal **Next**. Mit Train Sim World das Häkchen beim Fahrplan-Mod lassen, dann **Install**. UE4SS und der Mod sind schon dabei.
4. In Steam bei den Startoptionen von Train Sim World `-HTTPAPI` eintragen und das Spiel einmal starten.
5. Auf Deutsch umstellen: **Settings**, **Language**, **Deutsch**.

**Den Mod ausschalten, einschalten oder neu installieren:** Einstellungen, Train Sim World 7. Die .bat-Dateien gibt es nicht mehr.

**Ausbilder aus der Ferne:** Der Fahrer klickt im Reiter **Ausbilder** auf **Ich fahre: Schlüssel zeigen** und schickt den Schlüssel einem Freund. Der gibt ihn auf derselben Seite ein und sitzt am Fdl-Pult: anrufen, Störungen auslösen, Befehle schreiben, Drehbücher laden. Beide brauchen nur CabMate und Internet.

**Schweiz:** Befehle, Ausbilder-Pult und Drehbücher gibt es dort nicht. Schweizer Befehle haben eigene Formulare, Texte und Regeln, und dafür fehlt eine verlässliche Quelle. Statt etwas Unrealistisches zu zeigen, lässt CabMate sie weg.

Alles mit Bildern: [Installationsanleitung](RailoX-CabMate-Installation-DE.pdf) · [Handbuch](RailoX-CabMate-Handbuch-DE.pdf) · [Ausbilder-Modus](RailoX-CabMate-Ausbilder-Modus-DE.pdf) · [Drehbücher](Drehb%C3%BCcher/RailoX-CabMate-Drehbuecher-DE.pdf)

## Good to know
For simulation only, not for real railway operation. RailoX CabMate is a fan project and is not connected to Deutsche Bahn, ÖBB, SBB, Dovetail Games or Zusi.
Data and licences: [LICENCES.md](LICENCES.md).

Station positions: open data of Deutsche Bahn (CC BY 4.0), from the package [db-stations](https://github.com/derhuerst/db-stations). Schematics and map: © OpenStreetMap contributors (ODbL).
