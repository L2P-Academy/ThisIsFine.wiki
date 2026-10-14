# Codekonvention

Diese Seite beschreibt **vorgeschlagene Teamregeln** für einheitlichen Java-Code. Sie sind anhand des vorhandenen Projekts formuliert und sollten im Team bestätigt werden.

## Benennung

- Klassen: `UpperCamelCase`, z. B. `TaskRepository`, `GameController`.
- Methoden und Variablen: `lowerCamelCase`, z. B. `getAllTasks()`, `isActive`.
- Konstanten: `UPPER_SNAKE_CASE`, z. B. `ROWS`, `COLS`.
- Pakete: kleingeschrieben, z. B. `model`, `view`, `controller`, `launcher`.

## Formatierung

- In Eclipse **Source → Format** bzw. `Strg + Shift + F` verwenden.
- Einheitliche Einrückung und Leerzeichen; keine unnötigen Leerzeilen.
- Imports sauber organisieren und unbenutzte Imports entfernen.
- Aussagekräftige Bezeichner und Kommentare verwenden; keine Kommentare, die nur den Code wiederholen.

## Struktur

- **Model:** Daten und Zustände, z. B. `TaskModel`.
- **View:** Darstellung und UI-Ereignisse, z. B. `GameView`.
- **Controller:** Ablaufsteuerung, z. B. `GameController`.
- **Repository:** Sammlungen von Model-Objekten, z. B. `TaskRepository`.

## Zusammenarbeit

1. Vor der Arbeit aktuellen `master` beziehen.
2. Für eigene Änderungen einen separaten Branch nutzen.
3. Änderungen lokal prüfen, formatieren und kompilieren.
4. Vor dem Commit sicherstellen, dass keine Merge-Konfliktmarker (`<<<<<<<`, `=======`, `>>>>>>>`) im Code stehen.
5. Aussagekräftige Commits und einen Pull Request erstellen.
6. Review-Kommentare bearbeiten; erst danach mergen.

## Qualität

- Code muss mit den verwendeten Konstruktoren und Methoden anderer Klassen zusammenpassen.
- Neue Funktionalität möglichst durch nachvollziehbare Tests absichern.
- Keine Zugangsdaten oder privaten Informationen committen.
- Rechtschreibung in Benutzertexten prüfen.
