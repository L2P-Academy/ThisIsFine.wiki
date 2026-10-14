# Qualitätssicherung

## Worum geht es?

Bei unserem Java-Projekt **ThisIsFine** arbeiten mehrere Personen am selben Spiel. Damit die einzelnen Teile am Ende zusammenpassen, achten wir auf verständlichen Code und prüfen neue Funktionen auf Fehler.

## Wie gehen wir vor?

- Jede Aufgabe wird möglichst über ein GitHub-Issue festgehalten.
- Änderungen werden in einem eigenen Branch entwickelt und anschließend über einen Pull Request zusammengeführt.
- Vor dem Zusammenführen sollte geprüft werden, ob der Code verständlich ist und das Projekt weiterhin startet.
- Wenn Fehler auffallen, halten wir sie im passenden Issue fest oder erstellen ein neues.
- Nach einer Korrektur prüfen wir die betroffene Funktion erneut.

## Was sollten wir im Spiel testen?

| Bereich | Was wird geprüft? |
|---|---|
| Spielstart | Öffnet sich das Hauptmenü? |
| Neues Spiel | Wird die Spielansicht angezeigt? |
| Steuerung | Lässt sich der Spieler wie vorgesehen bewegen? |
| Aufgaben | Sind die sieben Aufgaben vorhanden und stimmen ihre Anfangszustände? |
| Gegenstände | Funktioniert das Einsammeln? |
| Menü und Pause | Reagieren die Schaltflächen wie vorgesehen? |
| Ton | Werden vorhandene Sounds korrekt abgespielt? |

**Stand:** Diese Tabelle ist eine Checkliste für die weitere Entwicklung. Sie bedeutet nicht, dass alle Punkte bereits erfolgreich getestet wurden. Einige Funktionen sind noch in Arbeit.

## Umgang mit Fehlern

Wenn etwas nicht funktioniert, beschreiben wir kurz:

1. **Was wurde gemacht?** Zum Beispiel: „Neues Spiel“ angeklickt.
2. **Was sollte passieren?** Die Spielansicht sollte erscheinen.
3. **Was ist tatsächlich passiert?** Zum Beispiel: Das Fenster bleibt leer.

So können andere Teammitglieder den Fehler leichter nachvollziehen und beheben.

## Unser Ziel

Am Ende soll das Spiel möglichst fehlerfrei starten, die wichtigsten Funktionen sollen zusammenarbeiten und der Code soll für die Gruppe verständlich bleiben.