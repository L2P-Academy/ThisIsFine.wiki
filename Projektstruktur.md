# Projektstruktur

Hier wird kurz erklärt, wie unser Java-Projekt **ThisIsFine** aufgebaut ist und wo sich die wichtigsten Dateien befinden.

## Projekt-Explorer

```text
ThisIsFine/
├── res/
│   ├── img/        Bilder und Hintergründe
│   ├── sfx/        Musik und Soundeffekte
│   └── sprites/    Grafiken für Spielobjekte
└── src/
    ├── launcher/   Start des Spiels
    ├── controller/ Steuerung des Spielablaufs
    ├── model/      Daten, z. B. Spieler und Aufgaben
    └── view/       Fenster und Spielansichten
```

## Wichtige Klassen

| Klasse | Aufgabe |
|---|---|
| `Launcher` | Startet das Programm. |
| `MenuView` | Zeigt das Hauptmenü an. |
| `GameView` | Stellt die Spielansicht dar. |
| `GameController` | Übernimmt Teile der Spielsteuerung. |
| `PlayerModel` | Speichert Informationen zum Spieler. |
| `TaskModel` | Beschreibt eine einzelne Aufgabe. |
| `TaskRepository` | Enthält die sieben angelegten Aufgaben. |
| `ItemModel` | Speichert Informationen zu Gegenständen. |

Daneben gibt es weitere Klassen, zum Beispiel für Feuer, Kamera, Sounds, Terminal und Pausenmenü. Einige Funktionen sind noch in Entwicklung.

## UML – einfacher Überblick

Unser Projekt ist grob in drei Bereiche aufgeteilt:

- **Model:** Speichert Daten wie Spielerposition, Aufgaben und Gegenstände.
- **View:** Zeigt Menüs und das Spiel an.
- **Controller:** Verarbeitet Teile der Spiellogik und Aktionen.

Die Klassen sind noch nicht überall vollständig miteinander verbunden. Ein detailliertes UML-Diagramm kann ergänzt werden, wenn die Struktur feststeht.

## View-Entwürfe

Im Projekt gibt es bereits Java-Klassen für das Hauptmenü, die Spielansicht, das Pausenmenü, die Game-Over-Ansicht und das Terminal. Eigene Screenshots oder Entwürfe können hier später eingefügt werden.

## GitHub-Basics & Branches

Wir bearbeiten Aufgaben über **Issues** und arbeiten für Änderungen in eigenen **Branches**. Anschließend können die Änderungen über einen **Pull Request** geprüft und in `master` übernommen werden.

Weitere Informationen: [[Entwicklungsprozess]]