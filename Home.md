# Kostengünstige Aussenfüllanlage

## Abstrakt:
Um zu fast jeder Zeit an Pressluft zu kommen haben sich Aussenfüllanlagen bewährt.
In diesem Projekt soll eine einfache Lösung vorgestellt werden.
Sie besteht aus leicht verfügbaren Bauteilen ( größtenteils Arduino ) und soll unter 50€ kosten.

## Anforderungen: 
    • Einloggen von registrierten Nutzern
    • Starten des Füllvorgangs
    • Enden des Füllvorgangs
    • Ausloggen
    • Abrechnen des Füllvorgangs ( Guthaben )
    • automatischer Stopp nach 30 Minuten
    • BackUp-Funktionalität

## kommerzielle Lösungen: 
Es gibt verschieden Lösungen inkl. Luftmassenmessung.
Diese Kosten ab 2000 €
Zielsetzung: 
Möglichst kostengünstig eine Möglichkeit schaffen einen Kompressor zu starten und zu stoppen.

## Materialbedarf: 
    1. Arduino Mega 2560
    2. 16x2 LCD 
    3. RFID R522
    4. SD-Shield
    5. 1 Kanal Relais-Shield
    6. 4 Taster
    7. 7-Pol Steckverbindung
    8. 8-Pol Steckverbindung
    9. entsprechende Kabel
    10. Prototyping-Shield ( inkl. Zugehörige PinHeader
    11. 10k= Potentiometer
    12. 3 x 1kO Widerstand
    13. 220 O Widerstand
    14. passende Trägerplatte

( ich habe sehr viel steckbar ausgeführt, daher noch Pin-Header und Buchsenleisten, ein Gehäuse 85x55x35 und selbstklebendes Klettband)
Zusammenbau: 

LCD mit Potentiometer und Widerstand versehen, entsprechend der Verkabelung mit dem Prototyp-Shield verbinden
RFID-Shield mit der entsprechenden Verkabelung mit dem Prototyp-Shield verbinden
SD-Schild mit dem Prototyp-Shield verbinden
Die vier Taster mit dem Prototyp-Shield verbinden

Software einspielen

## Bedienung:
### User:

Bei Willkommensbildschirm 
    • Nutzer-Tag vor den Kartenleser halten

Bei Name + Kontostand 
    • Ausloggen → Ausloggen :-)
    • Füllen Start → Füllvorgang wird begonnen

Bei Füllen läuft
    • Füllen Stop → Füllvorgang wird beendet

### Admin:

Nutzer hinzufügen
    • Name, Tag-Nummer und ggfs. Kontostand auf Karte schreiben
    • Anzahl Nutzer auf aktuellen Wert einstellen

BackUp erstellen
    • einloggen, Karte wechseln und ausloggen

## Konfiguration:
Es besteht die Möglichkeit im Programm den Punkt „debug“ auf 'false' zu setzen und so alle seriellen Ausgaben zu verhindern.

## Anschlußbelegung:

### RFID
innen 7-fach Pinheader - Stecker 7-Pol

Bez.		Farbe	Stecker-#	Pin-#
MISO	gelb	5			50
SCK		blau	4			52
SDA / SS	weiss	3			53
MOSI	grün	2			51
GND	braun	7			GND
3,3		rot		1     			3,3 Volt
RST
		grau	6

### Display
innen 16-fach Pinheader - Gehäuse Stecker 8-Pol

Bez.		Farbe	Stecker-#	Pin-#
DB7		rosa	8 			4
DB6		grau	7			5
DB5		gelb	6			6
DB4		grün	5			7
E		blau	2			8
RS 		weiss	3			9
VDD	rot		1			5 Volt
GND	braun	4			GND	

### Cardreader
6-fach Pinheader

Bez.		Farbe	Stecker-#	Pin-#
MISO	gelb				50
SCK		blau				52
SDA / SS	weiss				43
MOSI	grün				51
GND	braun				GND
3,3		rot		     			5 Volt


### Relais

Bez.		Farbe	Stecker-#	Pin-#
In1		grün				31
Vcc		rot					5V
Gnd	schwarz				GND
