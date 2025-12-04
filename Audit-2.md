Audit 2: 

Herzlich willkommen.
Schön, dass wir Sie heute auf unseren neuen Projektstand bringen können.
Aber wodrum geht es überhaupt nochmal? 

Die Idee ist es das kaum erfahrbare Bildarchiv in ein interaktives, lebendiges Ausstellungserlebnis umzuwandeln.

Zunächst soll der Fokus auf der Bildklassifikation liegen.

Die Rohform des Materials ist unzugänglich, daher war der erste Schritt eine starke Reduktion und Strukturierung: 
Als Stichprobe wurde das Jahr 2021 ausgewählt und die relevanten Bilder nach Jahreszeiten geordnet.

[Hier ist der Code der sich um die Klassifikation kümmert]

Kern des Code zur Bildklassifikation ist ein eigener Parser, der die Bilder automatisch auswählt und nach Jahreszeiten sortiert. 
Eine wichtige Erkenntnis dabei war, dass Die EXIF-Daten unbrauchbar sind, weil sie nicht den echten Aufnahmezeitpunkt entsprechen. Daher wurde die Logik komplett umgestellt.

Die Lösung war es direkt mit den Dateinamen zu arbeiten, denn diese enthalten den tatsächlichen Timestamp.

Der Parser durchsucht alle Tagesordner und prüft ob das Jahr relevant ist und ordnet dann die Bilder der jeweiligen Jahreszeit zu.
Von jedem Tag wählt er genau ein Bild. Und zwar das, das zeitlich am nächsten an 12:00 Uhr liegt.
Anschließend werden die Bilder in einem definierten Zielordner abgelegt.

Mit diesem Verfahren wurde die komplexe Bildmenge reduziert.

[...]

Als Nächstes soll es um die konzeptionellen Modellen gehen — also das Domänenmodell und die Architektur.

Schaut man sich das Domänenmodell an, lässt sich der aktuelle Stand des Projekts in Iteration 2 einordnen.
Das Modell dient vor allem dazu, alle Beteiligten auf einen Nenner zu bringen. 

Besonders soll es aber um das neu angefertigte Architekturmodell gehen. 
In diesem wurde die Gesamtarchitektur möglichst kleinteilig modelliert. 
Zu sehen sind die einzelnen Komponenten und wie sie miteinander kommunizieren. 

Wichtig zu erwähnen ist, dass in dieser Version der ursprüngliche Plan abgebildet ist. Die Anbindung des Antilatency Systems und der Systemlogik war zunächst in Unity geplant. 

Im Arbeitsprozess wurde aber klar: Unity ist für unsere Anwendung unnötig schwergewichtig.
Es soll sich eher in Richtung einer headless Installation, über leichte Hardware wie einen Raspberry Pi bewegen — kombiniert mit einer Webkomponente, die unsere Medienausgabe, Steuerung und Interaktion übernimmt. Hier kommt dann endlich der WebDev Schwerpunkt ins Spiel.

Das bedeutet auch: unser Architekturmodell wird in der nächsten Iteration vollständig angepasst.
Erwünschte Vorteile dadurch sind

mehr Stabilität und 
leichter Anwendbarkeit