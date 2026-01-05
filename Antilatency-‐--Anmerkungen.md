- Jeder Kamera wurde eine ID vergeben im Antilatency-Service
- Nanorouter verwenden, um alle Geräte in ein Netzwerk zu schließen
  -> die Geräte können sich dann alle anpingen
  -> in das Netz einwählen, wenn wir andere Geräte haben
- Der Raspberry Pi fungiert als Host und empfängt die Daten von den Controllern
  -> im Script kann man einstellen, dass der Pi automatisch startet, wenn er an den Strom angeschlossen wird
- Three.js für das Frontend -> Ersatz für Demo-App
  -> Hört auf MQTT und erstellt eine Box pro Gerät
- Websocket, um sich mit dem MQTT-Broker zu verbinden???
- MQTT Explorer: UI für den Broker -> Welche Daten werden empfangen:
  -> Stability:
      0 -> Die Sicht ist nicht da
      1 -> Die Sicht ist vorhanden, aber ist kurz davor diese zu verlieren
      2 -> Die Sicht ist vollständig vorhanden / Stabile Sicht
  -> Damit könnte man das Controller-Feedback regulieren
   
