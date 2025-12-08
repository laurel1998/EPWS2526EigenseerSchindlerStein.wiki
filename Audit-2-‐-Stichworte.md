- Herzlich Willkommen zum zweiten Audit
- Wodrum geht es eigentlich nochmal? 
- Idee ist es das schwer zugängliche Bildarchiv des KTDS-Labors in ein interaktives, lebendiges Ausstellungserlebnis zu verwandeln
- Damit das möglich wird, musste zunächst Ordnung in das Bildmaterial gebracht werden

- Fokus zunächst auf Bildklassifikation [Code zeigen, Parser unten]
- verschiedene Ansätze, erste lauffähige Version sortiert nach Dateinamen 
- Ziel der Bildklassifikation: starke Reduktion und Strukturierung der Daten auf (repräsentative) Stichprobe des Jahres 2021 - relevante Bilder nach Jahreszeit sortiert
- Kern des Code = Parser 
- Dieser filtert nach Dateinamen, diese enthalten tatsächlichen Aufnahmezeitpunkt und wählt genau das Bild aus das am nächsten an 12 Uhr mittags liegt
- Anschließend werden die Bilder in einem definierten Zielordner abgelegt
- Mit diesem Verfahren konnte die große Bildmenge reduziert werden und dient als solide Grundlage für die weitere Entwicklung
- ABER wesentliches Problem -> Jahreszeiten lassen sich nicht nach Monat voraussagen
- Stichwort: Schnee im April [Beispielbild verlinkt]
- Um der Ungenauigkeit entgegenzuwirken, ist eine detaillierte Analyse der Bilder für einen späteren Projekzeitpunkt möglich, vorerst aber nicht geplant
- Denn die aktuelle Sortierung ist als Datengrundlage erstmal ausreichend

- Konzeptionelle Modelle: 
1. Domänenmodell: Version3 - aktuell in Iteration2

-> schafft gemeinsames Verständnis und hilft zu sehen an welchem Punkt das Projekt steht

2. Architekturmodell:

- einzelne Systemkomponenten und wie sie miteinander kommunizieren 
- in dieser Version ursprünglicher Plan 
- im Prozess wurde deutlich, Unity ist unnötig schwergewichtig für unseren Use-Case 
- Tendenz zur Zeit in Richtung headless, MQTT und RasperryPi
- Überarbeitung des Architekturmodells bereits geplant