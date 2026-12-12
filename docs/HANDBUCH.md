# GARGOYLE – Handbuch

GARGOYLE ist ein 8-Bit-Drone-Synth für das M-VAVE FM-1. Die Klänge kommen aus den Soundchips der alten Heimcomputer,
Konsolen und DOS-Spiele: Pulswellen und Rauschen des NES, die 4-Bit-Wellen des Game Boy, Arpeggio-Akkorde und
Ringmodulator des C64, die schmutzigen Zähler des Atari POKEY, die FM der AdLib-Karte, der 1-Bit-PC-Lautsprecher.
Daraus werden Drones: Ab Werk blendet jeder Klang langsam ein, das Echo macht aus den Chip-Tönen eine Fläche, und
WANDER lässt alles von selbst langsam wandern. Kein Hall – stattdessen ein Echo, das mit DECAY zum Nebel wird.

## Start

Das Startbild: GARGOYLE im Gewölbe, die vier Fackeln brennen und ihr Licht flackert über die Wände. Eine Taste oder
ein Knopf überspringt das. Nach dem Start ist es still (HOLD aus): PLAY schaltet HOLD an, dann bleibt der Drone stehen.

## Der Bildschirm

- **Links oben:** der Raum. Jede Seite hat ihren eigenen Raum mit eigenem Monster, so weiß man sofort, wo man ist:
  SUMMON ein Ork, GROOVE ein Skelett, SETUP die Schatzkammer, ECHO die Kristallkugel, RITUAL ein Schleim, LORE ein
  Betrachter, SPELL das Wasser mit dem Tentakelmonster. Mit WRATH ab der Hälfte erscheint der Drache. FREEZE macht
  alles eisblau, gehaltenes SAVE zeigt die Schatzkammer.
- **Rechts:** die Kuppel mit der Nummer des Algorithmus (im GROOVE die 16 Schritte), die Seite, HOLD, Oktave, Akku
  (drei Herzen).
- **Die vier Helden:** die Regler K1–K4, jeder mit fester Farbe und Waffe: Rot (Schwert), Orange (Axt), Grün (Bogen),
  Blau (Stab).
- **Unten:** der Algorithmus und was gerade gedreht wird.

## Die Seiten – ein Regler, ein Parameter

| Taste | Seite | K1 | K2 | K3 | K4 |
|---|---|---|---|---|---|
| HOME | SUMMON | CURSE | HORDE | RUNE | ALCHEMY |
| HOME 2× | GROOVE | DENSITY | BREATH | DISTANCE | TEMPO |
| HOME 3× | SETUP | LEVEL | HUMAN | FOLLOW | TUNE |
| FX | ECHO | ECHO | HAUNT | DECAY | DEPTH |
| ENV | RITUAL | TORCH | PORTAL | AWAKEN | SLUMBER |
| EDIT | LORE | CREEP | WANDER | BITS | VOLUME |
| GLO | SPELL | AGE | AURA | SPEED | WIDTH |
| LFO 1–4× | OMEN I–IV | RATE | SHAPE | POWER | PATH |

- **CURSE** (Mitte neutral): Kreuzmodulation – links Ringmodulation, rechts Sync oder FM (je Algorithmus).
- **HORDE** (Mitte neutral): die Stimmen – links kommen Oktaven darunter dazu, rechts werden sie verstimmt.
- **RUNE:** die Wellenform, die Pulsbreite oder die Tabelle.
- **ALCHEMY:** je Algorithmus etwas anderes – beim Drehen steht unten, was.
- **ECHO** (trocken/nass), **HAUNT** (Rückkopplung; links Ping-Pong, ganz außen endlos), **DECAY** (aus Echos wird
  Nebel: erst dumpfer, dann verwaschen zu einer Fläche, ganz oben körnig wie 8 Bit), **DEPTH** (die Zeit, 5 ms bis
  0,7 s; sie schwankt leicht wie ein altes Band).
- **TORCH** (Mitte offen; links Tiefpass, rechts Hochpass), **PORTAL** (Tonhöhe, eine Raste = ein Halbton, ±24),
  **AWAKEN** (Anstieg), **SLUMBER** (Ausklingen).
- **CREEP**: alles gleitet – die Tonhöhe bis 12 s, und jeder Regler zieht langsam nach (bis 8 s), so werden
  Bewegungen am Regler zu langsamen Übergängen. **WANDER**: der Klang wandert von selbst – Stimmung der Stimmen
  (bis ±70 Cent), Klangfarbe, Filter (bis 1,5 Oktaven), Panorama und Lautstärke atmen, jeder Weg in seinem eigenen
  langsamen Tempo. **BITS** (16 bis 1 Bit), **VOLUME**.
- **AGE** (die Abtastrate, bis hinunter auf 2 kHz), **AURA** (ein Resonator auf Grundton, Quinte und Oktaven: die Chip-Töne klingen nach und werden zu einer
  schwebenden Fläche – der Schlüssel zum Drone), **SPEED** (
  Arpeggios und Muster, 1–60 Hz – die Bildrate der alten Spiele ist 50/60), **WIDTH**. Die SPELL-Seite gilt für alle
  Algorithmen gleich.
- **OMEN I–IV**, vier LFOs – LFO drückt weiter von I bis IV (die Nummer steht in der Kuppel, jede Kugel hat ihre
  Farbe: violett, grün, bernstein, blau). Jeder ist eine Welle, die mehrere Regler zugleich bewegt; landen zwei auf
  demselben Ziel, zählen sie zusammen (für alle Algorithmen gleich): **RATE** (frei von
  einer Welle pro Minute bis 20 Hz; läuft der GROOVE, in Notenwerten: 4 Takte bis 1/32, an jedem Takt ausgerichtet,
  auch mit MIDI-Clock), **SHAPE** (SINE, TRIANGLE, SAW, SQUARE, STAIRS – das Dreieck in 8 Stufen wie im Chip –,
  CHANCE – je Welle ein Zufallswert, DRIFT – weicher Zufall, der gleitet, SWELL – langsam an, schnell zurück,
  HEART – lub-dub, BOUNCE – ein fallender Ball, CHAOS – ein Lorenz-Attraktor, nie zweimal gleich, TURING – 8 Stufen
  im Kreis, selten ändert sich eine), **POWER** (wie stark; ganz links aus), **PATH** (wohin – immer der Klang, nie das
  Stereofeld): BREATH (das Filter atmet zu und auf, leiser im Ausatmen), FLAME (ein tiefes Filter-Auf-und-Zu),
  HAUNT (Vibrato bis ±60 Cent), AURA (der Resonator schwillt an), RUNE (Welle, Pulsbreite, Tabelle und ALCHEMY
  wandern), CURSE (Ring / Sync / FM pumpen – springt wie ein Arpeggio), DECAY (Bits und Abtastrate zerfallen im
  Takt), STORM (alles), MORPH (schiebt den Klang zum nächsten Algorithmus und zurück), TORCH (dreht den TORCH-Regler selbst: um die
  Mitte herum mal Tiefpass, mal Hochpass; steht TORCH schon links oder rechts, schwingt es um diese Stellung). Tipp: mit wenig AURA (GLO) hört man RUNE und CURSE am deutlichsten. SHAPE und PATH springen je Raste eine Stufe. Die Kristallkugel
  im Bild pulsiert mit.

Bipolare Regler rasten in der Mitte zwei Rasten lang ein.

## Die 16 Algorithmen (PRESET)

| Nr. | Name | Woher | ALCHEMY |
|---|---|---|---|
| 1 | TORCHLIGHT | zwei NES-Pulswellen | wie schnell die Pulsbreite wandert |
| 2 | CRYPT CHOIR | der Game Boy: zwei Pulskanäle, der 4-Bit-Wellenkanal, Teiler-Raster, Sweep, Hochpass | Puls / Welle (die Welle in 3 Lautstärken) |
| 3 | GOBLIN CHORDS | C64-Arpeggio als Akkord | über wie viele Oktaven |
| 4 | DRAGON BREATH | NES-Rauschen, fast ein Ton | Rauschen / Puls |
| 5 | PC SPEAKER | 1 Bit, drei Töne im Wechsel | RealSound |
| 6 | POKEY CURSE | Atari-Polynom-Zähler | der zweite Kanal |
| 7 | SID RITUAL | C64 Ring und Sync | das Verhältnis |
| 8 | ADLIB HALL | OPL-FM | der Multiplikator |
| 9 | BEHOLDER | drei Pulse mit Tracker-Vibrato | wie wild das Vibrato |
| 10 | TREASURE | FM-Glöckchen | das Glockenverhältnis |
| 11 | SKELETON MARCH | Dreieck-Bass und Rausch-Ticks | wie dicht |
| 12 | MAGE TOWER | Welle wandert Puls → Säge → Dreieck → Tabelle | wie schnell von selbst |
| 13 | THRONE OF BONES | Oktav-Arpeggio | wie viele Oktaven |
| 14 | PIT OF DOOM | Frequenzteiler, logisch gemischt | wie tief |
| 15 | WIND OF ABYSS | Rauschen durch einen wandernden Bandpass | wie schnell der Sturm |
| 16 | SPELLBOOK | zufällige Töne einer Tonleiter | wie weit sie springen |

**ALGORITHM** dreht QUEST, den **MORPH**: stufenlos vom Algorithmus in den nächsten (TORCHLIGHT → CRYPT CHOIR …,
SPELLBOOK → TORCHLIGHT). Der nächste klingt dabei mit seinen eigenen Reglern, dazwischen klingen beide; ganz links
ist der MORPH aus. **REC** = FATE: würfelt Tabellen, Verstimmungen, Muster und die Varianten (Welle, Akkord,
Tonleiter bei CRYPT CHOIR, GOBLIN CHORDS, TREASURE, SPELLBOOK) neu (1 s gehalten: auch RUNE und ALCHEMY). **SEQ** 1 s gehalten: der Klang zurück auf den Werksklang;
weiter gehalten bis 3 s: **alles auf INIT** – alle 16 Algorithmen, SPELL, die vier OMEN, WRATH, die Regler des GROOVE
und FREEZE. Die Snapshots bleiben.

## WRATH (SELECT)

Ein Makro über allem, gemacht für live: CURSE bis zum Anschlag, die Horde verstimmt, das Echo spukt, die Bits brechen
weg, alles wird älter und schneller. 4 Schritte pro Raste; ab der Hälfte erscheint der Drache. Bleibt beim Wechsel.

## Der GROOVE

HOME zweimal, REC schaltet an und aus, ALGORITHM wählt den Style: HEARTBEAT, FOOTSTEPS, STONES, CHAINS, WINGS, RITUAL,
BELL, BONES, RUMBLE, TORCH. Die Geräusche klingen wie die Soundeffekte alter Konsolen und DOS-Spiele: Rechteck,
4-Bit-Dreieck, das Rausch-Register, Lautstärke in 16 Stufen, 60 Änderungen pro Sekunde, 6 Bit am Ende. Alle sind auf
den Grundton gestimmt. DENSITY, BREATH (der Drone pumpt mit), DISTANCE (weit weg im Echo), TEMPO; im SETUP LEVEL,
HUMAN, FOLLOW, TUNE. Eine MIDI-Clock übernimmt das Tempo.

## Weitere Tasten

PLAY: HOLD. ARP: FREEZE (das Echo hält). SAVE (ohne Taste): speichern – ist es still, sofort; klingt es noch, sobald es still
ist (so springt der Klang nie). Alles speichert sich ohnehin von selbst, wenn es still ist. Snapshots: 27 Stück, auf jeder Taste einer. SAVE halten + eine Taste legt den Klang ab, SEL halten + die Taste holt
ihn zurück; dabei leuchten die belegten Tasten, und unten im Bild zeigt eine kleine Tastatur, welche belegt sind.

## MIDI

Noten auf allen Kanälen, Pitch Bend ±2, CC 1 RUNE, CC 70–73 CURSE, HORDE, RUNE, ALCHEMY, CC 75 WRATH, Clock / Start /
Stop für den GROOVE.

## MIDI CC

Jeder Regler per MIDI CC (jeder Kanal), dasselbe Schema in jeder swtdr34mz-FM-1-Firmware: K1-K4 jeder Seite, die
Seiten in ihrer Reihenfolge, ab CC 20; 0..127 über den ganzen Weg des Reglers.

| Seite | K1 | K2 | K3 | K4 |
|---|---|---|---|---|
| SUMMON | 20 | 21 | 22 | 23 |
| GROOVE | 24 | 25 | 26 | 27 |
| SETUP | 28 | 29 | 30 | 31 |
| ECHO | 32 | 33 | 34 | 35 |
| RITUAL | 36 | 37 | 38 | 39 |
| LORE | 40 | 41 | 42 | 43 |
| SPELL | 44 | 45 | 46 | 47 |
| OMEN I | 48 | 49 | 50 | 51 |
| OMEN II | 52 | 53 | 54 | 55 |
| OMEN III | 56 | 57 | 58 | 59 |
| OMEN IV | 60 | 61 | 62 | 63 |

**PROGRAM CHANGE** 0..n wählt den Algorithmus (1 = das zweite usw.). Die bisherigen CCs bleiben (1 RUNE, 70-73, 75 WRATH).
