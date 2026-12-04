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
15 Wellen und Endlosmodus, 3 Bosse, 5 Wagen (4 freischaltbar), 9 Waffen mit 4 Stufen, 50 Teile,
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
