# Projekt Tauchlampe („Fish Blaster“)

## Hinweis
Bei diesem Projekt handelt es sich um ein Schulprojekt, dass im Rahmen des "Mikrocontroller Projektkurses" am
Engelbert-Kämpfer-Gymnasium in Lemgo entstand. Auf den folgenden Seiten dokumentiere ich meine Arbeit daran.

## 1. Projektidee
Ziel meines Projektes war es, eine leistungsfähige sowie effiziente wasserdichte LED-Lampe zu entwerfen und zu bauen, um sie bei Nachttauchgängen einzusetzen. Des Weiteren soll sie ein OLED Display enthalten, um die verbleibende Akkuladung sowie Helligkeit und Temperatur anzuzeigen. Als Spielerei sollte ein Bluetooth Modul integriert werden. Die Steuerung der Lampe sollte über zwei Reedkontakte erfolgen; einer für heller bzw. an, einer für dunkler bzw. aus.
<br><br>
## 2. Hardware Umsetzung
### 2.1 Leuchtmittel
Als Leuchtmittel setze ich [dieses](http://www.led-tech.de/de/High-Power-LEDs-Cree/CREE-Module/7-x-CREE-XM-L-U2-auf-Kupfer-Rundplatine-LT-1847_120_117.html?cross=1847) LED Modul der Firma der LED-Tech ein. Auf ihr befinden sich 7 CREE XM-L U2 LEDs. Die Wahl fiel auf dieses Modul, da es sich um moderne Emitter handelt, die bei hohem Lichtstrom eine gute Effizienz erreichen. Zudem kann die Abwärme über die Kupferplatine besser als bei Platinen aus anderen Materialien an das Lampengehäuse abgeführt werden.
Gebündelt wird das Licht mit [dieser](http://www.led-tech.de/de/High-Power-Zubehoer/Polymer-Optiken/CREE-7-Fach-Linse-12°-LT-1730_106_108.html) Optik, der mit dem schmalsten für diese Platine verfügbaren Abstrahlwinkel (12° Vollwinkel).
Unter Vollast emittiert die Platine bei einem Verbrauch von ca. 80 Watt bis zu 7200 Lumen. Da dies in etwa einem 350 Watt Baustrahler entspricht, erhielt die Tauchlampe den Namen **„Fish Blaster“**.  An dieser Stelle wurde deutlich, dass die Lampe dimmbar sein muss, um weder Mittaucher noch Lebewesen unter Wasser zu gefährden. <br>
Bilder: [Vergleich (1000 Lumen Fahrrad Lampe)](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/vergleich1.jpg), [Vergleich (Tauchlampe)](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/vergleich2.jpg)

### 2.2 LED Treiber
Entsprechend habe ich mich für einen über PWM dimmbaren LED Treiber entschieden. Als Treiber kam zudem nur eine Step-Up Konstantstromquelle infrage, da die LED Spannung mit bis zu 28V deutlich über der normaler Akkus liegt. Außerdem handelt es sich bei einer LED um einen Halbleiter, daher kann sich bei einer konstanten Spannung ein nicht genau vorhersagbarer (Bauteilabweichung), möglicherweise viel zu großer Strom einstellen. Deshalb werden Konstantstromquellen zur Ansteuerung von Power LEDs bevorzugt.
Zunächst entschied ich mich für den LED Treiber [„LED Senser V2“](http://pcb-components.de/index.php?page=shop.product_details&flypage=garden_flypage.tpl&product_id=110&category_id=7&option=com_virtuemart&Itemid=64) der Firma PCB Components. Für Testzwecke montierte ich das Leuchtmodul auf einen alten Kühlkörper, in das ich Gewinde an passenden Stellen gebohrt hatte. Eigentlich reichten mir die 1.35 Ampere dieser KSQ, jedoch zerstörte ich sie versehentlich, als die Spannung des Akkus einbrach. Daraufhin erwarb ich die [LED Senser Extreme](http://pcb-components.de/index.php?page=shop.product_details&flypage=garden_flypage.tpl&product_id=107&category_id=7&option=com_virtuemart&Itemid=64) mit der ich die LED nun mit 3 Ampere ansteuere.<br>
Bilder: [Kühlkörper](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/k%C3%BChlk%C3%B6rper.jpg),
[Emitter und Optik](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/emitter_und_optik.jpg)

### 2.3 Ein - und Abschaltung
Um eine **Tiefentladung des Akkus** zu verhindern, muss meine Tauchlampe komplett abschaltbar sein. Das erreiche ich mit folgendem selbstentworfenem Schaltungsteil:<br>
![Selbstabschaltung](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/abschaltung.png)<br>
Wird Keepalive auf Low gezogen, dann wird T1 in die Sättigung getrieben, das Gate des Mosfets wird geladen, der Strom kann fließen. Der Spannungsabfall am Mosfet ist selbst bei hohen Strömen vernachlässigbar gering.
Liegt an Keepalive kein Potential an oder wird gegen High geschaltet, dann sperrt T1, das Gate des Mosfets wird über R7 entladen und der Stromfluss von GND nach BAT- ist unterbrochen. GND wurde anschließend im gesamten Schaltplan als "Minuspol" verwendet, um alles abschalten zu können.

Das Einschalten erfolgt durch zwei Reedkontakte zwecks Wasserdichtigkeit. Wie erwähnt, einer für mehr Licht, einer für weniger.
D.h., dass beide Reedkontakte Keepalive gegen BAT- schalten. Dioden ermöglichen das getrennte Auswerten der Schalterzustände. Als Problem stellt sich jedoch heraus, dass bei geöffneten Schalter über R9 Batteriespannung am AVR anliegen würde, welche weit über den technischen Spezifikation des AVRs liegt.
Eine erste Lösungsidee war die Verwendung eines Spannungsteilers. Wie sich zeigte müssen sehr hohe Widerstände verwendet werden, weil sonst über T1 der Mosfet und damit die gesamte Tauchlampe aktiviert wird. Diese Idee wurde letztendlich verworfen, weil der Spannungsteiler nicht auf die variable Batteriespannung (9V - 14V) ausgelegt werden konnte. Bei entladenem Akku wäre sonst kein sicheres HIGH Signal mehr am AVR erkannt worden, bzw. bei geladenem Akku, läge eine unzulässig hohe Spannung an.
Stattdessen wird jetzt eine einfache Lösung bestehend aus jeweils (für jede Reedkontakt) einer Diode (D4 und D5) und einem Pullup(R11 und R12) gegen 5V verwendet. Ist der Schalter nicht betätigt liegen nicht - wie sonst - über R9 14,4 Volt sondern über den Pullup 5V an. Wird der Schalter betätigt sperrt die Diode nicht mehr und der Eingang des Mikrocontrollers wird auf LOW (BAT-) gezogen. Softwaremäßig muss diese Lösung aber noch **entprellt** werden, weil kein Entstörkondensator verbaut wurde.<br>
![Schalterauswertung](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/auswertung.png) <br>
Die Tauchlampe kann nun also durch die Reedkontakte eingeschaltet werden, wobei sich die Schalterstellung auswerten lässt. Da Keepalive permanent gegen Low gezogen werden muss, um die Tauchlampe eingeschaltet zu lassen (darum "Keepalive"), übernimmt das im eingeschalteten Zustand der AVR über T3, der so zudem die Möglichkeit besitzt, sich und den Rest der Lampe bei entleerter Batterie oder auf Wunsch des Nutzers auszuschalten.

### 2.4 OLED Display
Um aktuelle Temperatur, Batteriespannung, Helligkeit, u.s.w. dem Nutzer darzustellen, wurde ein OLED verbaut, dass sich gerade in dunkleren Umgebungen gut ablesen lässt. Bei dem verbauten [Modul](http://www.ebay.de/itm/New-3-3V-0-96-128x64-OLED-Display-Module-SSD1306-Arudino-AVR-Blue-6800-iic-/261068643292) handelt es sich um ein Display mit einem SSD1306 Controller, der sich über die Bibliothek „U8Glib“ ansteuern lässt. Mehr dazu unter Software Umsetzung.
Eine Schwierigkeit war, dass das OLED 3,3V Spannung benötigt, die Logikspannung der AVR Schaltung aber bei 5V liegt. Darum wurde ein 3,3V Spannungsregler und ein Levelshifter (4050D) verwendet.
Das Display wird im SPI Modus angesteuert, dazu müssen auf der Rückseite alle drei 0 Ohm Widerstände in die Position „0“ gelötet werden oder mit Lötzinn eine Brücke hergestellt werden. <br>
![OLED in Aktion](https://raw.githubusercontent.com/Fluepke/Tauchlampe/master/Bilder/OLED_in_Aktion.jpg)<br>
Weitere Bilder: [OLED Rückseite](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/OLED_rueckseite.jpg), [3,3V Spannungsversorgung](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/3V3.png), [OLED Ansteuerung](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/OLED_ansteuerung.png)

### 2.5 Bluetooth
Als Spielerei verbaute ich ein [HC-06 Bluetooth Modul](http://m2.img.dxcdn.com/CDDriver/sku.121326.pdf), das dank Breakout Board 5V kompatibel ist und mit Rx sowie Tx gekreuzt direkt an den AVR angeschlossen werden kann. Über [AT Commands](http://wiki.pinguino.cc/index.php/SPP_Bluetooth_Modules#HC-06.2FLinvor_v1.4.2Fv1.5_firmware_versions) setzte ich vom Mikrocontroller aus (über BT funktionierte dies nicht) den Namen des Bluetooth Gerätes auf "Tauchlampe" und die Baudrate auf 9600.
Der HC-06 kann entweder nur als Slave oder als Host agieren, in meinem Fall als Slave. D.h. er selbst kann sich nicht mit anderen Geräten koppeln, stattdessen muss dies ein anderes Gerät (bspw. ein Smartphone oder Computer) durchführen. Dazu muss ein Pin eingegeben werden. Der Standardpin ist 1234.
Einmal gekoppelt stellt dieses Modul eine Art "Brücke" des seriellen Ports über Bluetooth dar. Von einem Computer aus kann nun wie auf eine normale serielle Schnittstelle darauf zugegriffen werden. Unter Linux ist es etwas komplizierter, dort muss [rfcomm](http://linuxcommand.org/man_pages/rfcomm1.html) (siehe auch [hier](http://embeddedprogrammer.blogspot.de/2012/06/ubuntu-hacking-hc-06-bluetooth-module.html)) benutzt werden.

### 2.6 5V Stepdown Regler
Ein Linearregler wie bspw. der [7805](https://www.sparkfun.com/datasheets/Components/LM7805.pdf)er kamen aus Effizienzgründen nicht infrage. Bei einer Eingangsspannung von 14 Volt müssten 9 Volt am Regler abfallen, bei (theoretischen) 0.5 Ampere Stromaufnahme der Mikrocontrollerschaltung mit Display ergäben das 4.5 Watt Verlust in Form von Wärme, die abgeführt werden müssten.
Stattdessen setze ich einen [L5973AD](http://www.reichelt.de/L-5973-AD/3/index.html?&ACTION=3&LA=446&ARTICLE=109303&artnr=L+5973+AD&SEARCH=L+5973+AD) als Schaltregler ein. Der verwendete Schaltplan entspricht mehr oder weniger dem Referenzschaltplan aus dem [Datenblatt](https://cdn-reichelt.de/documents/datenblatt/A200/DS_5973_AD.pdf). In der Darstellung fehlt ein Kondensator zwischen der Eingangsspannung und GND.<br>
![5V Stepdown](https://raw.githubusercontent.com/Fluepke/Tauchlampe/4435ebfd08d3bc9d79be3098aefe7d1394ed6836/Bilder/5V.png)

### 2.7 Verschiedenes
Zum Programmieren des Chips habe ich einen [ISP Header](http://de.wikipedia.org/wiki/Atmel_AVR#Programmierschnittstelle) verbaut.
Außerdem habe ich eine Status LED verbaut.

### 2.8 Vom Schaltplan zur Platine
Nachdem die oben beschriebenen Schaltungselemente auf dem Steckbrett mit einem Arduino getestet wurden, entstand der gezeigte Schaltplan in EAGLE CAD. Aus diesem entwickelte ich dann eine zweiseitige Platine, die mir gefräst und durchkontaktiert wurde.
![Platine von unten](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/PCB_bot.jpg)
Danach habe ich die Platine bestückt und verlötet, was bei der verwendeten Baugröße 0603 nicht unbedingt einfach war.
Bilder: [Vorderseite der Platine](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/PCB_top.jpg), [CAD Ansicht](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/PCB.png)

### 2.9 Gehäuse
Das Gehäuse der Tauchlampe ist als Tanklampe erstellt worden, dies bedeutet, dass Akkutank und Lampenkopf einzelne Bauelemente sind, die über Kabel wasserdicht verbunden sind.
Der Lampenkopf hat neben der Aufgabe, die Elektronik vor dem Wasser zu schützen, die Funktion, Wärme von LED und Treiber abzuführen.
Aus diesem Grund wurden in den Lampenkopf auf der Drehbank Kühlrippen gestochen.
Der Lampenkopf ist so ausgelegt, dass man von der einen Seite die LED erreichen kann; von der anderen Seite Treiber und Elektronik.
Auf der LED Seite wird die Dichtigkeit durch Verpressung zweier O-Ringe auf die Glasscheibe erreicht. Zudem ist das Glas von einem gepresstem O-Ring umrundet, um ein Aufeinanderliegen von Glas und Aluminium zu vermeiden.
Auf der Rückseite wird in eine Aussparung der LED Treiber mit einem Wärmeleitpad geklebt. Da die Einstiche für die Kühlrippen versehentlich zu tief geraten sind (Fehlplanung meinerseits), wurden zwei der drei Gewinde, die der Fixierung der LED dienen, durchgebohrt und die Kabel der LED so zum Treiber geführt.
Über den Treiber wird dann meine Platine eingeklebt. Um die Platine an den Treiber anschließen zu können, wurde eine Aussparung in die Platine gefräst.
Die Dichtigkeit auf der Rückseite soll durch das Verpressen von O-Ringen mittels einer gefrästen Platte erfolgen, die ein Verrutschen des O-Ringes verhindern soll. Um ein Betrachten des OLEDs zu ermöglichen, soll in ein Gewinde der rückseitigen Platte ein [Ölschauglas](http://www.ganter-griff.de/?cmd=normblatt&guid=c3fac346-3129-4ffa-9c84-c68c1f852646&LCID=1031&pageID=14) geschraubt werden. Das Kabel für die Stromversorgung soll über eine Kabelverschraubung wasserdicht herausgeführt werden.

## 3. Software Umsetzung
### 3.1 Hinweise
Da meine Hauptplatine aufgrund des 5V Schaltreglers nicht funktioniert, wird ein [Arduino](http://arduino.cc/), an den die gesamte Hardware angeschlossen wurde, zur Steuerung eingesetzt.
Die Software ist in der Arduino IDE geschrieben, um auf einfache Weise eine Beta-Software umzusetzen. In Zukunft stelle ich mir eine Umsetzung in C und oder Assembler vor.
Die Software bis ins kleinste Detail zu beschreiben ist an dieser Stelle unmöglich. Stattdessen habe ich im Code zahlreiche Kommentare eingefügt, um das Verständnis von diesem zu erleichtern und erkläre hier die grobe Funktion von diesem.

### 3.2 Code
Der gesamte Code ist (in der aktuellsten Version) in [meinem Repository](https://github.com/Fluepke/Tauchlampe) wiederzufinden. [Dies](https://github.com/Fluepke/Tauchlampe/blob/master/Code.ino) ist der Link direkt zum Code.
Auf dem OLED Display wird in der momentanen Version der Akkuladezustand sowie die Lampenhelligkeit (in Form eines Balkens und in Prozent) dargestellt. In Zukunft soll zudem noch die Temperatur der LED und der Bluetooth Verbindungsstatus angezeigt werden. Außerdem soll zukünftig von der Akkuspannung der Mittelwert gebildet werden, um das Flackern der Zahlenwarte auf dem Display, dass durch die Störung des LED Treibers entsteht, auszugleichen.
Wird einer der Reedkontakte betätigt, erscheint im Display ein Signal (+ bzw. -) und die Lampe wird dementsprechend gedimmt.
Per Bluetooth und per serieller Schnittstelle kann auf die Lampe zugegriffen werden. Dazu habe ich eine kleine Android App entwickelt, von der momentan der Quelltext aufgrund eines Festplattencrashes fehlt.
Mit der ist es möglich, die Helligkeit zu regulieren sowie die Lampe auszuschalten.
Bilder: [Screenshot](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/screenshot.png)

## 4. Ausblick
Auch wenn die Platine in der aktuellen Version, wegen des Schaltreglers nicht lauffähig ist, werde ich an dem Projekt weiterarbeiten und eine neue Platine erstellen. Wenn die Platine soweit lauffähig ist, werden die Arbeiten an dem Gehäuse (insbesondere dem Akkutank) fortschreiten.