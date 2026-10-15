## Detection (Kamera)
- Kamera hat Sichtbereich (Kegel) -> Spieler läuft in Kegel -> Detection Bar (oben) steigt
- Anderer Fall: Spieler verlässt Sichtbereich -> Detection Bar sinkt
- Detection Bar bei 100%: Zeit läuft schneller ab, bei Terminalzugang: Kamera/Alarm ausschalten -> Zeit wieder normalisieren!

## Siegbedingungen (Spielziel)
- alle Tasks erfüllt

## GameOver-Bedingungen
- Zeit abgelaufen

## Timer
- soll rückwärts laufen, vorab festgelegte Zeit: 15 Min. (zum Testen 60 Min.)

## Feuermechanik
- Feuer zufällig irgendwo im Raum
- Random-Class skaliert mit Server-Temperatur (Hacking erwärmt Server)
- evtl. isBurning-boolean für Tiles der Weltkarte

## Terminal-Sperre
- 5 Versuche
- bei 5 Fehleingaben: Terminal gesperrt (Umgehen mit Neustart)
- GameOver oder Alternative: Master-Passwort finden

## Wärmeentwicklung (Server)
- Wärme steigt mit fortlaufender Zeit
- bei jedem Benutzen / Hacken des Terminals entsteht etwas mehr Wärme
- Darstellung über Progressbar im Server