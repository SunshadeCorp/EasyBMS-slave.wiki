Die BMS Slaves können in zwei Modi versetzt werden:
1. Single - die Zellen eines Batteriemoduls werden mit nur einer BMS Platine standalone gebalanced
1. Multi - die Zellen mehrere Batteriemodule werden über mehrere, verteile BMS Platinen gebalanced und über Headunit koordiniert

Der Singlemodus kann verwendet werden, wenn keine Master-Einheit voranden ist oder nur ein Modul vorhanden ist. Das BMS balanced hier auf Basis seiner eigenen Daten. Falls verfügbar, sendet das BMS die Daten an den MQTT Server.

Im Multimodus werden die Messwerte aller Slaves per WLAN zur Master-Unit gesendet. Innerhalb der Masterunit läuft ein Pythonscript, dass das Gesamtbalancing übernimmt. Zu den Aufgaben dieser Masterunit gehört außerdem:
* WLAN-Hotspot für alle Slaves anbieten
* MQTT Broker für alle Slaves anbieten
* Die gesendeten Daten der Slaves auswerten
* Die zu entladenen Zellen bestimmen
* Die Ausgangssignale an die Slaves senden
* Bei jeder Art von Störung, Verbindungsabbrüchen oder unerwünschten Messwerten müssen die Hauptrelais (per GPIO am Raspberry angeschlossen) geöffnet werden


