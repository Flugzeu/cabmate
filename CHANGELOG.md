# Changelog

All versions from 23 December 2026, 11:00 (German time): **1.17 to 2.10**.
The newest version is always on the [release page](https://github.com/Flugzeu/cabmate/releases/latest).

## 2.10

- **Scripts without an instructor**: at the desk, next to "Load", there is now "Drive alone" ("Allein fahren"). The desk closes and everything in the script happens by itself at its place on the line. CabMate calls, answers and sends the Befehl of the script, as it does with random events. No other random events come meanwhile. The page Instructor shows that a script runs, and ends it.
- **Refuelling alone**: where a script ends with refuelling, the Transportleitung (TP) calls during the journey and says so.
- **Radio**: after a call, the next one now also comes while the GSM-R page is not open. Before, it could wait until the page was opened again.

## 2.09

- **Shunting to the fuel point**: the message "Rangieren" has a third choice, "Tanken". The driver calls the pointsman (Weichenwärter): "in Gleis 5, Rangierbereit zur Tankstelle", or "an der Tankstelle, Rangierbereit nach Gleis 5" for the way back. The pointsman repeats it and says "Der Fahrweg wird eingestellt. Geht gleich los!". It works with an instructor and alone, on every route.
- **Calling the pointsman**: "Weichenwärter" in the GSM-R (key 5, Zielwahl) now also offers the Rangieren message without an instructor. Before, only the number 1351 did.
- **Script RB 88 Miltenberg – Aschaffenburg**: after the arrival in Aschaffenburg the railcar shunts to the fuel point, refuels and shunts back. If you do not want that, go straight to the last step.

## 2.08

- **Schematics**: finished pictures for 7 Austrian and 2 Swiss routes (Kreuzlingen – Schaffhausen and Erstfeld – Bellinzona), for Heilbronn – Eppingen – Bretten and for 26 more German routes that are driven in Zusi 3. The Map page of the Instructor Mode now also follows the Austrian and Swiss timetables. OpenStreetMap has almost no signals for Switzerland, so these pictures show hardly any.
- **Scripts (Drehbücher)**: 249 scripts for 73 routes. New are Heilbronn – Bretten, 6 Austrian routes and 26 Zusi routes.
- **More events in every script**: at least 4 below half an hour, 5 below an hour, 7 above an hour and 10 above two hours. Longer lists scroll while the script runs.
- **Stations**: the stops of the AVG line Heilbronn – Bretten and about 180 more stations in Germany, Austria and Switzerland are in CabMate's own list, so "stations not found" no longer appears for them.

## 2.07

- **Driving on after a Zwangsbremsung in Zusi 3**: the train stayed braked when CabMate connected to the levers, or was closed, during a Zwangsbremsung. The brake is now always given back. CabMate also no longer presses Notaus: in most cabs (BR 450, 423, 425 and others) it is a switch that stayed on, with the pantograph down and the power locked.
- **Scripts on the tablet**: the list is now scrolled by the browser itself.

## 2.06

- **Scripts:** the routes are sorted from A to Z and have a search field. It finds routes, trains and stations: "Lohr" finds Aschaffenburg – Gemünden, "Koln" and "Koeln" find Köln. On the tablet the list now follows the finger without a delay.

## 2.05

- **Instructor Mode:** "La in 2 km" is no longer offered on the desk and in its event menus. The button "La 2 km ahead" on the normal Instructor tab stays.
- **Scripts:** the lists of routes and trains scroll with the wheel, a finger or the bar at the side. The arrow buttons are gone.
- **Zwangsbremsung in Zusi 3**: CabMate now takes over the brake of the leading loco and empties the main brake pipe, which does not depend on the levers of the cab. The other ways stay as a reserve. When Zusi's TCP server is not running, a red line at the top says so and what to do.
- **Train Sim Classic**: a Quick Drive now starts at its real first station (Karlsruhe Hbf instead of Forchheim). CabMate reads the start from the scenario and brings its own list of 5,388 German stations, so it no longer waits for the map server.
- **TRS 6000**: the keys Anmelden and Abmelden show a box with a straight arrow into it and out of it.

## 2.04

- **Switch levers off**: every lever has its own switch in the Hardware tab, and "All levers" at the top switches all of them. A lever that is off moves nothing in the sim, for every loco, until you switch it on again. (Zusi 3 reads the levers itself, so the switches do not work there.)
- **Scripts (Drehbücher)**: 150 scripts for 40 German routes, at least three for each and in both directions, where possible with a long-distance train. Choose the route first, then the train. No script needs a mistake of the driver: every fault comes by itself, for example a defective 500, 1000 or 2000 Hz magnet.
- **A train ahead**: when you are too fast for the train in front, a field to the left of the clock says "Beharren" or "Rollen" with the speed, and PV, GV or FV for the kind of train. On the PC and on the web page.
- **Speed column**: the speed that is valid now always stands at the lower left.
- **Schematics**: the signs Bksig, Asig, Zsig and so on now point to a signal, and signals no longer cross each other. Your own pictures in `schematics\edited` stay.
- **Announcements**: external announcements with or without a welcome.
- **Radio**: MESA 23 with Anm and Abm, new symbols for the TRS 6000.
- **Installation**: no .bat files any more. The timetable mod for Train Sim World is installed, switched off and switched on with buttons in the Settings. New: an installation guide (German and English), which the installer can open.
- **Switzerland**: no Befehle, faults and instructor desk there, because we do not know the Swiss rules well enough. CabMate says so where you would look for them.
- **Round buttons** everywhere.
- **Documents**: manual and instructor guide brought up to date, the sources of the timetables as a PDF, a new README with many pictures.

## 2.03

- **Zwangsbremsung in Zusi 3**: the brake now goes to emergency at once, together with the throttle. If the main brake pipe keeps its pressure, the other ways follow 0.4 seconds apart.
- **Speech**: "Bahnhof" is spoken with a long "o", also in names such as Hauptbahnhof.
- **Updates**: CabMate reads new versions straight from the public release page and needs no update key any more. A download that breaks off goes on where it stopped.
- **Documents**: the instructor PDFs are up to date (scripts, demo mode, La boards, events on the map), and the route map shows all 43 lines.

## 2.02

- **Zwangsbremsung in Zusi 3**: CabMate now tries the ways to brake one after the other (Notaus and the brake valve, the valve at its other end, then the valve's keys) until the main brake pipe loses its pressure, and holds the one that works until the driver frees it. It does so without the lever page. The log says which way worked, or that none did.
- **Timetable in Train Sim Classic**: a Quick Drive from Karlsruhe to Offenburg started in Forchheim when the last drive had ended in Offenburg. CabMate now looks for the start again when the new drive has loaded, and takes the line from Karlsruhe Hbf instead of the one from the freight yard.
- **Lok key, Wenden**: new words: "Hallo, liegt im Führerraumwechsel. Das Fahrzeug ist störungsfrei." or a fault from the list or in your own words. "Führerbremsventil abgesperrt", "Direkte Bremse in Lösen" and "Federspeicherbremse angelegt" can be ticked; only what is ticked is said and repeated.

## 2.01

- **Feste Bremse** has its own icon: a wheel with a brake block pressed against it. On the instructor's desk, in the schematic and in the bar at the top, on the PC and on the web page.
- **Map**: the stops are shown as points, without lines between them.
- **Speech**: Dresden is spoken with a long "e", and "Stadt" as "Schtadt", also in names such as Darmstadt and Dresden-Neustadt.

## 2.00

- **RW, Linkes and Rechtes Gleis** (Coswig - Radebeul - Dresden-Neustadt): both tracks are now always on the list, also when stations such as Radebeul Ost are among the stops ahead. The way you tap is the one that is taken, even if the list has changed in the meantime. In Train Sim Classic, RW also shows the other lines that have the train's stops.
- **La**: the A board (Lf 2) shows where a made-up La or one from the instructor begins, and the E board (Lf 3) where it ends, for four seconds or until you click it. On the PC and on the web page.
- **Signal halt, Heißläufer, Feste Bremse**: the Fahrdienstleiter only says "Halte vor dem Esig in Kilometer ... an", no longer "mit einer Vollbremsung".
- **Key for the Zugbegleiter** (hat): the ZubCall sound starts at once and is about as loud as the ringing; before, it came after a second of silence and was hardly to be heard. An instructor hears it as well, instead of the normal ringing.

## 1.99

- **S5 and S6 Rhein-Main** read again from their Ersatzfahrpläne. New: S5 Friedrichsdorf - Frankfurt Süd, S6 Friedberg - Frankfurt Süd and S6 Frankfurt Süd - Friedberg.
- **S5 Frankfurt Süd - Friedrichsdorf** put right: the speeds from Frankfurt Süd to Ostendstraße and before Galluswarte, missing signals (for example Frankfurt West), the S-Bahn tunnel, and 400 m that were missing at Frankfurt Hbf tief.
- The S-Bahn lines show the speeds for trains with 140 km/h.
- Regional and long-distance trains no longer get the S-Bahn line through the tunnel.
- Importing such an Ersatzfahrplan PDF yourself gives the same result.
- **Lok key**: only the small symbol in the corner of the display shows, nothing rings, and the other cab just says "Hallo". The key again, R or the handset ends it.

## 1.98

- **Map tab**: the schematic is below the map, and the handle between them changes their share. **+ Event** puts a fault, a call, an SMS and more on the line; it happens by itself when the train passes, without an instructor.
- **OpenRailwayMap** is shown in its style "Signalling", in the Map tab and on the instructor's desk.
- **Verminderte Bremshundertstel**: the highest speed of the route and all speeds up to 20 km/h below it are now 5 km/h lower, shown inverted.
- **Transportleitung**: when you do not know the answer, it says that it will check. In the Settings you choose whether it calls itself Transportleitung or Verkehrsleitung.
- **GSM-R popped out**: the device and its telephone are on the screen by themselves, without a window around them. The Meldungen appear during a call.
- **Key 3** calls the ZES, with its own symbol and the announcement that the number is not in service (`sounds/gsmr/zes.wav`).
- **Lok key** (brackets joined by a bar): calls the other cab at any time, with the Meldung "Wenden". The TRS 6000 has its own symbol for it. It is no longer a key lock.
- **Updates**: a new version is loaded in the background and installed when you restart or close CabMate.

## 1.97

- **Timetable km**: a station where the km changes has the km of the line you arrive on, as in the printed Buchfahrplan (Priestewitz 4,5, then 84,7). The jumps around Coswig are put right as well.
- **Edit mode**: the km in "Edit line" is the one the timetable shows, and the km you type is shown exactly as typed. Older edits are shown as you typed them, too. "Add signal / ¥" also works with the km of the timetable.
- **RW**: Rechtes Gleis between Coswig, Radebeul and Dresden-Neustadt, in both directions, next to Linkes Gleis. Towards Coswig the km go back to 32 - 34 behind Radebeul Nord, as on the EBuLa.
- **Icons**: new station, new ¥ and new El signals (all square), on Windows and on the web.
- **Zusi**: the ¥ of the switch areas is there.
- **Fahrdienstleiter**: he uses the names and km that you have edited.
- **Feste Bremse and Heißläufer**: once you have said that the train need not be examined, the Halt and the fault go away on their own, also when the call is already over.
- **Nothaltauftrag for another train**: there is nothing to do for you any more, so no info card comes up.
- **Buchfahrplan PDF**: four timetables with Rechtes Gleis (6019 to 6022).

## 1.96

- **Zwangsbremsung**: the yellow mark says the reason again: "Geschwindigkeitsüberschreitung" (500 Hz), "WT nicht zeitgerecht betätigt" (1000 Hz) or "2000 Hz Zwangsbremsung". "PZB Zwangsbremsung, assist with Emergency Brake and Sand" is now on the info card.

## 1.95

- **Meldungen**: the list is as wide as its longest text, and the horizontal scrollbar is gone. A slim white mark shows the position instead of the vertical bar. You can drag it.
- "Bremse untersucht" and "Bremsanzeige" have their own icons.
- **Documents**: the button to invert the colours is at the front of the bar.
- **Drehbücher**: the Zwangsbremsungen now come from a defective PZB magnet, never from a mistake of the driver.

## 1.94

- **Less space on the disk**: the map keeps at most 30 MB of downloaded tiles. The oldest ones go, and load again when you look there.
- CabMate deletes the files that older versions have unpacked in the Temp folder. That can be more than 1 GB.

## 1.93

- **Drehbücher and demo mode**: no Zwangsbremsung 1000 Hz any more. In its place comes one with 500 Hz, 250 m before the signal.

## 1.92

**Demo mode for the instructor**
- Press the green call button of the instructor desk five times quickly: a train then drives Köln - Düren - Aachen by itself, on the PC and on the web. No simulator needed.
- Its driver answers calls, repeats Meldungen, takes Befehle, stops at signals and reacts to every fault. The matching Drehbuch is loaded and tells you what to do.
- Five more presses end the demo. Nothing of it reaches a real train.

**Drehbücher and Documents**
- Links in the Drehbücher: tap a situation to jump to it, or a Buchfahrplan page to open it on the other side.
- The Drehbücher also in dark, German and English. All of them are now in docs > Drehbücher.
- Side by side, each side has its own button to invert its colours.

## 1.91

**Drehbücher (scripts) for the instructor**
- New page "Drehbuch" in the instructor desk, on the PC and on the web. Choose a train and press Load at a situation: the events then stand on the line and come by themselves when the train passes. Without Load everything stays as before.
- Every step says what happens, what to do and what to say, in German and English. No railway knowledge needed. A Befehl can be prepared with one click.
- Every step names the Buchfahrplan, the page and what to look at.
- Four trains with two situations each: S8 and ICE Frankfurt - Wiesbaden, RE and ICE Frankfurt - Fulda. More routes will follow.
- The Drehbücher as a PDF (German and English) and the Buchfahrplan Deutschland are now installed with CabMate.

**Documents**
- Two PDFs side by side, with a handle to choose which side is larger, and a button to swap the sides.
- "Open" in the Drehbuch shows the script and the Buchfahrplan next to each other, on the right pages.
- Red and blue were swapped in PDFs. Fixed.
- The page no longer moves away when the window changes its size.

## 1.90
- **Schematic: large stations are white boxes** with the name of the station inside. This is for every station with more than 5 main tracks, or more than 7 with the sidings. The box reaches from one Einfahrsignal to the other; after it you see the tracks and signals again. New pictures for all 43 German routes, and the same for routes without a picture.
- Your own pictures in `schematics\edited` still come first. They have the same size as before.
- **Manual**: a new chapter shows what the instructor mode is and how to use it, together with the three browser links and what is new since 1.76. German and English.
- **Instructor manual** with five new chapters: schematic and map, events along the line, signal at halt, Heißläufer and feste Bremse, and the desk in the browser. German and English.
- English: "Anruf" and "An Bord" in the menu of the schematic are translated.

## 1.89
- **Instructor desk in the browser**: the whole Fdl-Pult, smartphone and Handgerät on a laptop or tablet. The browser draws it itself, sharp at every size, and answers a click at once. With a finger: hold a place on the track for its menu, two fingers zoom the map. Sounds and voices stay on the PC.
- **Three links in Settings** under "Tablet or browser access" (before: iPad / browser access): Timetable, Smartphone and Instructor desk. Each device opens only its own app. The old addresses still work.
- **GSM-R in its own window**: "Pop out" on the GSM-R tab, like the smartphone and the timetable. The window stays on top and remembers its place.
- GSM-R is no longer on the web page; it runs in the Windows app.
- English: "Radsatzlager" and "Wagen" on the examination page are translated.

## 1.88
- **Two new lists on the Checkliste tab: Heißläufer and Feste Bremse.** The right one opens by itself with empty boxes when the train is reported. The one for the feste Bremse asks for the Bremsanzeige in the cab: with Ja only the report to the Fdl is left, with Nein the examination follows step by step. Both are on the web page too.
- Fdl-Pult: the "Feste Bremse" button has the same icon as the orange mark at the top.
- **Fdl-Pult: the reply menu stays until you hang up.** Every button keeps its place when the driver replies, new ones join behind, and the page you have open is not changed.
- Untersuchen at the Scheibenbremse: the display shows only its two discs, without words.

## 1.87
- **Fdl-Pult: the answers stay open** after you have pressed one, so that you can send a second one. When the driver repeats, "Richtig" comes first and the answers from before stay behind it. They close when the call ends.
- The Fahrdienstleiter always repeats, too: "Verstanden" is gone wherever "Ich wiederhole" is offered.
- **Untersuchen on the web page** is drawn and measured by the browser itself, so the thermometer stays at your finger without a delay.
- **Zwangsbremsung**: the yellow mark now says "PZB Zwangsbremsung, assist with Emergency Brake and Sand". The reason (500, 1000 or 2000 Hz) is on the info card.
- **Feste Bremse has its own examination**, no thermometer any more. Choose the kind of brake at the whole train. **Klotzbremse**: kick against the Bremsklötze; they wobble when they are released. **Scheibenbremse**: the display at the car turns from red to green.
- New Meldungen to the Fdl: **Bremsanzeige** (the display in the cab shows the brake released, nothing has to be examined) and **Bremse untersucht**.
- **Signal at halt**: the pictures "Halt erwarten" and "Halt" appear on every tab, also over the radio and the smartphone. Before, they were only on the Timetable tab. When you stop earlier than 100 m before the signal, "Halt" appears there.
- **La from TSW at the right place**: its km was fixed when TSW first named it, often at the departure and kilometres away. Now it is corrected until the train reaches it, and the way to it is read at the same moment as the position of the train.

## 1.86
- **Own text for the driver**: in a call with an instructor, "Eigener Text" is always there, above the other Meldungen on the radio and also on the smartphone.
- **What the Fdl says is always repeated**: "Verstanden." is no longer offered in its place.
- **Info card for a HOA report** (Heißläufer, feste Bremse) and for a signal at halt: the yellow "i" shows the next step, on the PC and on the web page.
- **La list with the km of the timetable**: on lines whose km count down or jump, such as Heilbronn – Stuttgart, the list showed the km from the start of the route.
- A made-up La stands in the list as "La", like any other.
- **Untersuchen**: a Radsatzlager that is warmer than it should be is light orange.
- **Web page**: "Halt" and "Heißläufer" / Untersuchen have their own line under the header; on an upright iPad there was no room for them.
- **Web page**: a page that was opened before an update loads itself again.

## 1.85
- **Signal at halt**: the Fahrdienstleiter can set a signal at least 3 km ahead to Halt. It is a red line in the timetable. 1 km before it the picture "Halt erwarten" appears for 4 seconds, 100 m before it the picture "Halt". The simulator itself does not show it, so you stop there by yourself.
- **Befehl only at a standstill**: while the train runs, the Fdl first calls and tells you where to halt. The Befehl comes when the train stands. Most Befehle still come at a planned stop.
- **Heißläufer and feste Bremse**, from the instructor or at random (Instructor tab): the Fdl calls and names the Radsatz and the side. At the signal press **Untersuchen**: the train from the side, an arrow at the Radsatz, then the Drehgestell with a thermometer that you hold on the Radsatzlager.
- New Meldung to the Fdl: **Zug untersucht**. He repeats it, and the signal is clear again.
- **Fdl-Pult**: right click on a signal of the schematic to set it to Halt, new keys "Signal auf Halt", "Heißläufer" and "Feste Bremse" under Störungen, a red strip with the key "Fahrt", and a Befehl written while the train runs waits until it stands. Both sides need 1.85.
- All of it works on the iPad, too.
- New sounds for the Zwangsbremsung and the Notbremse.

## 1.84
- **One route stays one picture**: places in the timetable that the picture does not know, such as "Heilbronn Gbf Süd", no longer switch it to another drawing. The train and the events stay on it.
- **Zwangsbremsung in the Fdl chat**: the replies that belong to it (repeat, Weiterfahrt, Befehl kommt …) stay in their place during the whole call, and after it until the train has been told to go on.
- The Zwangsbremsung sound is the original recording again, without the noise filter.

## 1.83
- **Correct the position**: press "Position" above the timetable on the Fdl-Pult and click the row where the train really is. It runs on from there, and the simulator's own position takes over again as soon as it is right. Both sides need 1.83.
- **Schematic: the train no longer stands still** where the line km jump, for example between Wiesbaden Hbf and Wiesbaden Ost. The distance to the next stop is right there too.
- Aschaffenburg Hbf is no longer taken for Aschaffenburg Hochschule, and stations that TSW writes differently (Sued, Woerth) are found.
- Stations with the same name elsewhere no longer end up in the wrong place on the map.
- **Handle between the maps and the timetable**: drag it left or right to give one of them more room.
- **Zwangsbremsung** (500, 1000 and 2000 Hz): the voice from the train now says it three times instead of the generated tone.
- After a Zwangsbremsung the yellow text only says the reason. What to press is in the info card.

## 1.82
- **+ Events** is now in the head line of the Fdl-Pult, beside "Du bist: Fahrdienstleiter". It can be reached from every page and opens the schematic.

## 1.81
- **Fdl-Pult: schematic above, map below.** The handle between them gives one of them more room. The switch "Map | Schematic" stays in the Map tab.
- **One picture per route** for both directions, 43 routes, named by their places. A train runs from left to right or from right to left. They are in the folder `schematics` beside CabMate; a picture you have reworked goes into `schematics\edited` with the same name and is shown instead.
- **+ Events**: set a marker on the line and choose a fault, a Nothaltauftrag, a call, an SMS or crew on board. It is triggered when the train runs past it. Markers can be moved and deleted.
- **Click on the line** (right mouse button): the stations before and after it, and the km. On a signal: its name and km.
- Schematic: on some lines a track was missing between two stations, for example Aschaffenburg – Miltenberg. It is there now.

## 1.80
- **Announcement editor** in the Announcements tab: load the sound file of a whole route, mark or type where each announcement starts and ends, name it and save it. "Find next announcement" marks the next one by itself.
- "Station Departure" plays 20 to 30 seconds after leaving that station, "Station Arrival" 45 to 60 seconds before reaching it. With a timetable loaded, its stops are offered as names.
- Give the route a name, and load it again any time with **Own route**.
- **iPad and phone**: the keyboard opens in front of the page and no longer pushes it up. What you type is shown just above the keyboard when it covers the field.

## 1.79
- **Schematic map, new drawing**: only level tracks and switches, and every switch ends on a track at both sides.
- **Finished plans of all trained routes in Germany** come with CabMate. They are shown at once and without internet. Other lines are still worked out from OpenStreetMap data on the way.
- The signals of the timetable have their names on the plan, each with a line from the signal to its description.

## 1.78
- **Schematic map**: "Map | Schematic" at the bottom left of the map, in the Map tab and on the Fdl-Pult. It shows the tracks as straight white lines like in a signal box, with switches, signals, track numbers and the train. The data come from OpenStreetMap, as in OpenRailwayMap, and stay on the PC for 60 days.
- A Ril100 code shows the plan of that station, also without a train.

## 1.77
- **Zugführer an Bord** and **KiN an Bord** are now on the Haupt page of the Fdl-Pult, under the timetable.

## 1.76
- **New Zwangsbremsung icons** on the Störungen page of the instructor desk: a speedometer for 500 Hz, the pulled PZB lever for 1000 Hz and the signal at Halt for 2000 Hz, white like all the others.

## 1.75
- **Zwangsbremsung**: the yellow lamp 1000 Hz blinks beside the text until the PZB is freed.

## 1.74
- **Zwangsbremsung from the instructor**: 500, 1000 or 2000 Hz at the desk, and CabMate pulls the brake lever in the driver's sim to emergency. The levers do nothing until the train stands.
- The driver sees the reason on yellow: Geschwindigkeitsüberschreitung, WT nicht zeitgerecht betätigt, or 2000 Hz Zwangsbremsung. When the train stands, a click on it is PZB Frei.

## 1.73
- **Karlsruhe – Offenburg**: the Fernbahn between Rastatt-Süd and Offenburg with signals and speeds, both directions. ICE and IC take it by themselves, RE and RB stay on the Rheintalbahn.
- **RW** offers the way at the station where the ways split: Durmersheim or Ettlingen, Fernbahn or Rheintalbahn.
- Karlsruhe Hbf – Durmersheim is complete, and the distance near Abzw Dammerstock is right (it was 1.5 km too long).

## 1.72
- **Edit mode**: what you change with Edit and Done is saved for good, also after an update.
- **La**: the random ones are made once per line and stay the same for 24 hours. They no longer move.
- **Position**: right km in Zusi timetables on lines with km jumps. In Train Simulator Classic the position keeps running between stations.
- **Announcements** spoken from the timetable: after departure and before the next stop. Trigger external works at the same times.
- **Zugbegleiter over GSM-R**: the key with the cap keeps the call on the radio, with the Meldungen and the ZubCall sound.
- **Radio or phone**: ill passenger, Notbremse and BMA come over GSM-R, wheelchair and police by phone. CabMate accepts both ways every time.
- The Gleisarbeiter is gone from the instructor desk.
- New guide to the instructor mode in English and German, new route map, manual updated.

## Highlights
- **Instructor desk**: a friend can be your Fdl, BZ, Zugführer, KiN or Rangierer, call you, trigger faults and write a digital Befehl. It works alone, too.
- **Position and time mode**: more accurate in Train Sim World, and the timetable can run by the clock.
- **Smartphone**: search, Zuginfo with Wagenreihung, Nachrichten, phone calls with the crew, own window.
- **English and German**: the whole app in either language. The voices stay German, a bubble translates them.
- **One installer** with voices, timetables, UE4SS and the timetable mod.
- **New name**: RailoX CabMate.

## Instructor desk
**1.71**
- Tidier desk. "Hallo sagen" is at the top, the fault buttons are only here.
- The Standort is put together in parts, as on the driver's side.
- Names for the instructor and the driver.
- Meldungen and Befehle work without calling first. "Hallo, hier ist" comes only once per call.
- No spoken speed restrictions, they come as a Befehl.
- Optional direct connection with the position every second. Off by default, because both sides can then see each other's internet address.

**1.70**
- The link to a friend needs far fewer messages. CabMate says when the free server has no more for today.
- Everything on the desk works without a friend. While it is open, nothing happens at random.
- Zf or KiN is chosen at the top of the Instructor tab, or from the desk.
- New signal box icon for the Fdl. The Ww has the number 1351.

**1.69**
- Write a digital Befehl and check, change or decline the Standort.
- Start and send the Abfahrauftrag.
- See the driver's Zuglauf, Zuginfo, Nachrichten, La and simulator time.
- A warning when the connection is lost.

**1.67**
- Map and timetable of the driver. The Meldungen fit who is on the line.

**1.65 and 1.66**
- Every call of the driver rings at the desk, and Say calls the driver by itself.
- Dark mode. No random calls or faults while a friend is the instructor.

**1.62 to 1.64**
- Remote instructor with a key, then the new desk. It opens by itself when both are connected.

**1.38 and 1.52**
- Instructor buttons for a La 2 km ahead, wheelchair, police and a Nothaltauftrag elsewhere.

## Timetable, position and map
- **1.71**: the position no longer jumps. In time mode the timetable keeps running: tap the clock to stop it (red X), hold it for the satellite. The same on PC and web.
- **1.71**: several services picked the wrong line or direction, for example S1, S8, S9, Offenburg - Karlsruhe and Düsseldorf - Köln.
- **1.69**: train position in Train Sim World corrected, time mode added.
- **1.68**: Leipzig - Dessau with the right direction and all signals.
- **1.67**: Lindau - Bludenz complete in both directions.
- **1.60**: Planhalte are asked only when Train Sim World gives no times.
- **1.52**: second track in the web timetable.
- **1.43**: better position between stops that are far apart.
- **1.36 and 1.40**: Planhalte are asked only once, and the list closes properly.
- **1.35**: the map can be moved and zoomed freely.
- **1.32**: El 2 sign at the ÖBB Schutzstrecke.
- **1.24**: position diamond back in the web timetable.

## La
- **1.54**: the Langsamfahrsignal appears only for a random La.
- **1.46 to 1.48**: the La tab shows the source, one entry per La from Train Sim World, and signalled La stay listed. La are not written into the timetable.
- **1.31 and 1.34**: Langsamfahrsignal 1 km ahead of a random La, also for ÖBB and SBB.

## Smartphone
- **1.62**: calls start after the first call of the Zugführer.
- **1.41**: the web phone scrolls, and the Nachrichten match your drive.
- **1.31 and 1.34**: a telephone rings for calls, on the PC and on the web.
- **1.28 and 1.33**: own window that is just the phone. Web train card like the one in Windows.
- **1.27, 1.29, 1.31 and 1.34**: order a coffee and it arrives in the corner.
- **1.24 and 1.25**: phone calls with the Zugführer or KiN, a page for each kind of Nachrichten, coloured icons.
- **1.21 and 1.22**: search page, Zuginfo with Wagenreihung, Nachrichten, own web address for the phone.
- **1.17 and 1.18**: new whistle and ringtone.

## GSM-R, calls and voices
- **1.71**: less foreign accent in the voices.
- **1.71**: while the radio rings, the call key takes the call.
- **1.69**: Transportleitung with its own Meldungen, asks about delays. PZB Zwangsbremsung has a new reason and asks for 500 Hz in front of or behind the signal.
- **1.58**: lighter radio filter, no long pauses, whole numbers in announcements.
- **1.53**: passenger announcements after calls with the crew, with a setting for long-distance trains.
- **1.54**: your own calls no longer restart the 7-minute gap between random events.
- **1.49**: two speech bubbles in "Situation klären".
- **1.45**: a Nothaltauftrag for another train shows no info tab, and you ask to proceed where it was.
- **1.43 and 1.44**: calls about a delayed departure, callers say their first name, a rare crew name.
- **1.37 and 1.39**: four more radio voices, ten in all.
- **1.30, 1.33, 1.48 and 1.51**: TRS 6000 like the real unit.
- **1.19**: random events at least 7 minutes apart, Probedurchsage.
- **1.42, 1.63 and 1.66**: Cappuccino, Main and Tf are spoken correctly.

## App, languages and installation
- **1.65**: the yellow help panel folds in on all devices.
- **1.64**: install guide with pictures. The timetable mod now also works on a new PC.
- **1.63**: one installer for everything, updates without a key when the page is public.
- **1.61 and 1.62**: the installer sets up UE4SS and the timetable mod, also with a button in Settings.
- **1.58 and 1.59**: update bar with one-click install. Long Meldungen scroll.
- **1.55 to 1.58**: German interface, English mode with translated calls, timetable, La, Meldungen, GSM-R and smartphone.
- **1.50**: new name, RailoX CabMate.
- **1.27**: checklists for faults in Train Sim World.
- **1.26**: LZB checklist removed.
- **1.22 and 1.23**: Hardware tab and new menu icons.
- **1.20**: Checkliste tab with checklists you can tick, flowcharts in the help.
