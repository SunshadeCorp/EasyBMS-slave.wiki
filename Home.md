# Willkommen zur Easy-BMS Startseite

Dieses Battery Management System ist eine Kombination aus einer Openhardware Platine, dem IC LTC6804-1 und einem WLAN-fähigen Controller ESP8266 und ein bisschen opensource Code. Ich werde nach und nach alles hier posten. Geplant sind folgende technische Daten:

* 12-Zellen passives BMS pro Platine mit einer WLAN Schnittstelle passend für z.b. VW MEB Batteriemodule
* Kosten pro BMS Platine <20€
* Modulübergreifendes Balancing durch eine Headunit möglich
* Zwei Betriebsmodi
*    -Single - die Zellen eines Batteriemoduls werden mit nur einer BMS Platine standalone gebalanced
*    -Multi - die Zellen mehrere Batteriemodule werden über mehrere, verteile BMS Platinen gebalanced und über Headunit koordiniert
* Balancing mit relativ wenig Strom ~40mA, was aber für EV-Batteriemodule reicht
* Alle BMS Daten werden MQTT zur Verfügung gestellt

Nehmt es als Baustein für eure Projekte. Ich arbeite mit Absicht mit offenen Schnittstellen und stelle alles zur Verfügung, damit ihr es anpassen könnt.


