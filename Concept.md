## Ziel und MVP
Das Ziel des Projekts war es, den Büroalltag für den Einzelnen durch den Raspberry Pi, der mit einem Sense Hat ausgestattet wurde, angenehmer zu machen und zu erleichtern. Im Kontext des Reactive Office wurden deshalb Anforderungen aus dem Büroalltag definiert, welche durch die Fähigkeiten und Möglichkeiten des Raspberry Pis mit Sense Hat (im Folgenden Raspberry Pi) unterstützt werden können. 
Der Sense Hat verfügt über diverse Sensoren, zum Beispiel ein Thermometer, ein Geschwindigkeitssensor, ein Magnetometer und ein Luftfeuchtigkeitssensor. Zusätzlich hat er ein LED-Display, über das der Raspberry Pi kommunizieren kann. 
Das MVP ist ein handlicher Helfer, welcher wesentliche Faktoren, wie den Wasserhaushalt des Anwenders und die Luftqualität überwacht und den Anwender regelmäßig an Trink- und Lüftpausen erinnert. Des Weiteren kann die Verfügbarkeit des Anwenders einfach und deutlich kommuniziert werden. 
Erweiterte Funktionen wie die Koppelung des Anwesenheitsstatus an Anwendungen wie Microsoft Teams oder Microsoft Outlook wurden im MVP nicht umgesetzt. Grund hierfür waren Funktionalitäten wie die Überwachung der Luftqualität und des Wasserhaushalts, welche höher priorisiert wurden. 

## Funktionsbeschreibung 
Die Bedienung des Raspberry Pis wird in erster Linie über den eingebauten Joystick durchgeführt. Hier stehen, wie bei den Pfeiltasten auf einer Computer-Tastatur die Möglichkeiten "oben", "unten", "links" und "rechts" zur Verfügung. 
Sobald Der Raspberry Pi mit Strom versorgt ist, startet das Skript und ein Pixel leuchtet dauerhaft grün. Durch eine Aktion mit dem Joystick kann jetzt der Verfügbarkeitsstatus mitgeteilt und angezeigt werden. Nur wenn die Person verfügbar ist, werden weitere Aktionen vom Raspberry Pi durchgeführt. Folgende Einstellungen sind möglich: 
* Joystick nach oben: Die Person ist verfügbar. Auf dem Display erscheint eine Laufschrift "Hello", anschließend leuchtet das Display grün. Aktionen wie die Überwachung des Wasserhaushalts und der Luftqualität werden gestartet. 
* Joystick nach rechts: Die Person ist nicht verfügbar (Pause). Auf dem Display erscheint die Laufschrift "Break", anschließend leuchtet das Display gelb. Aktionen wie die Überwachung des Wasserhaushalts und der Luftqualität werden nicht durchgeführt. 
* Joystick nach unten: Die Person ist nicht verfügbar (Abwesenheit). Auf dem Display erscheint die Laufschrift "Good Bye", anschließend leuchet das Display rot. Aktionen wie die Überwachung des Wasserhaushalts und der Luftqualität werden nicht durchgeführt.

Der Zustand kann jederzeit gewechselt werden, indem der Joystick in eine andere Richtung betätigt wird.
 
Für die Erinnerung an Lüften und Trinken gibt es jeweils feste Zeitintervalle. Nach Ablauf des Lüfterinnerungs-Intervalls blinkt das Display rot und weiß, zeigt eine Laufschrift "AIR!" an und zeigt anschließend einen traurigen Smiley. Möchte man der Lüfterinnerung folgen, kann mit Betätigen des Joystick nach rechts der Lüft-Countdown (5 Minuten) gestartet werden. Nach dem Lüft-Countdown wird das Display blau, zeigt die Laufschrift "Airing completed" und einen lachenden Smiley. Das Lüfterinnerungsintervall wird zurückgesetzt. 
Möchte man der Lüfterinnerung nicht folgen, betätigt man den Joystick nach links. Damit wird die Lüfterinnerung ignoriert und eine Laufschrift "Ignore" angezeigt. Das Lüfterinnerungsintervall wird erneut zurückgesetzt. 

Die Trink-Erinnerung verläuft ähnlich. Nach Ablauf des Trink-Intervalls blinkt das Display rot und weiß, gefolgt von einer Laufschrift "DRINK!" und einem traurigen Smiley. Mit Betätigen des Joysticks nach links kann der Alarm ignoriert werden, es erscheint die Laufschrift "Ignore". Wird der Joystick nach rechts betätigt, erscheint die Laufschrift "Drink". und ein lachender Smiley wird angezeigt. 
In beiden Fällen wird das Trinkerinnerungs-Intervall zurückgesetzt. 

Bei der Kontrolle der Luftqualität wird zusätzlich die Luftfeuchtigkeit gemessen. Wenn eine Luftfeuchtigkeit von 60% überschritten wird, wird der Anwender ebenfalls zum Lüften aufgefordert. Der Alarm und die Bedienung verläuft dabei identisch zur regelmäßigen Lüfterinnerung.

## Eingesetzte Technologien und Services und deren Zusammenspiel





