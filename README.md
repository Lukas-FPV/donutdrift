# DONUT DRIFT – Die Sauer-Syndikat-Affäre

**Starten:** `DONUT-DRIFT.html` (eine einzige Datei) oder `index.html` doppelklicken (Chrome oder Edge). Keine Installation, kein Internet nötig.

## Spielidee
Dein Lieferwagen zieht eine Zuckerguss-Spur. Kreuzt du sie, schliesst sich ein Ring und alles darin wird
«gebacken». Je mehr Gauner im Ring, desto mehr Schaden. Deine Geschütze schiessen von selbst.

## Steuerung
| Aktion | Tastatur / Maus | Gamepad | Handy (Querformat) |
|---|---|---|---|
| Fahren | WASD oder Pfeile, oder linke Maustaste halten | Stick | Daumen auf die Strasse und ziehen |
| Driften (lädt Boost, loslassen zündet) | Leertaste, Shift oder rechte Maustaste | A | DRIFT-Knopf |
| Pause | Esc oder P | Start | Pause-Knopf oben rechts |

## Inhalt
15 Wellen und Endlosmodus, 3 Bosse, 11 Autos (10 freischaltbar, 6 davon in der Tuning-Halle), 17 Waffen mit 4 Stufen, 90 Teile,
3 Schwierigkeitsgrade, eigene Grafik, Musik und Soundeffekte (alles per Code erzeugt).

## Tipps
- Käse mit Wachsschild knackst du nur mit einem Ring.
- Ringe ab 3 Gegnern schützen dich kurz, ab 5 heilen sie dich.
- Gegner, die im Ring sterben, lassen öfter Bonus-Donuts fallen.
- Zwei gleiche Waffen derselben Stufe lassen sich verschmelzen.

## Für Entwickler
`CONTRACT.md` beschreibt die Module. Tests (Node):
`node dev/sim.js 3 1 rosa 1.4` (Bot spielt), `node dev/stress.js` (alle Wagen, Items, Waffen).

## Neu in V3
- **Zuckerfelder:** jeder Ring bleibt als Feld liegen (bremst, schadet, heilt). Ring im Feld = Glasur-Kombo.
- **Mutationen:** ab Welle 2 ändert jede Welle die Regeln (Rushhour, Blackout, Glatteis, Elite-Jagd, Zuckersturm, Sauerregen).
- **Arena-Gefahren:** Hafen = Kranlasten, Markt = Einkaufswagen, Burg = Säurestrahlen. Treffen auch Gegner.
- **Aufträge:** ein Bonus-Ziel pro Welle. **Story:** Prolog, Fahrer-Sprüche, Boss-Niederlagen. 4. Schärfegrad «Alarm».

## Neu in V6
- **Stabiler:** Absturz behoben, wenn ein Boss durch Gegenschaden stirbt. Bosse blinken bei Dauerfeuer nicht mehr durchgehend weiss.
- **Besserer Einstieg:** die Story verdeckt die Einführung nicht mehr, und im ersten Laden reicht das Geld immer für etwas. Beim allerersten Spiel zeigt ein Kreis, wo man fahren muss, und die Zuckerspur ist in den ersten zwei Wellen länger, damit der erste Ring sicher klappt.
- **Schnellerer Start:** die Wellen 1–4 sind kürzer und dichter, der erste Boss kommt rund 30 Sekunden früher.
- **Handy:** grössere Texte auf kleinen Bildschirmen.
- **Balance:** Mitternachts-Croissant und Vespa halten mehr aus, der Endlosmodus wird nach Welle 15 stetig härter.

## Neu in V5
- **8 neue Waffen mit eigenen Mechaniken:** Crème-brûlée-Brenner (Brand), Wunderkerzen-Rakete (zielsuchend), Zuckerstrahl-Laser (durchbohrt alles), Teigroller-Stampfer (betäubt rundum), Schoko-Gatling (dreht hoch), Münzschleuder (stärker mit vollem Beutel), Sirup-Spritze (heilt) und Eiskugel-Werfer (friert ein).
- **Waffenklassen mit Set-Boni:** Schnellfeuer, Präzision, Explosiv, Elementar, Nahkampf und Werkstatt, mit Boni bei 2, 4 und 6 Waffen.
- **33 neue Teile:** Durchschlag, Abpraller, Doppelschuss, Henker, Zuckerwürfel-Satelliten, Bäckerei-Geschütz, Streusel-Hagel, Phönix-Wiederbelebung, Zusatz-Waffenplatz und viele mehr.

## Neu in V4
- **Neues Menü-Design:** dunkle Panels, klare Karten in Seltenheitsfarben, grüne und rote Werte.
- **Garage als Autowahl:** Donut-Werkstatt und Tuning-Halle, die Autos stehen in 3D in ihren Garagen. Scrollen mit Pfeilen, Mausrad, Ziehen oder Tasten.
- **6 neue Autos:** Mokka Muscle, Zuckerrausch GT, Mitternachts-Croissant, Sahne-Kampfpanzer, Die Zitronenpresse und die legendäre Goldene Glasur.
- **Härteres Freischalten:** die neuen Autos brauchen Siege, Siege auf hohen Schärfegraden, riesige Ringe oder Welle 25 im Endlosmodus.
