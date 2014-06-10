# Projekt Tauchlampe („Fish Blaster“)

## 1. Projektidee
Ziel meines Projektes war es eine leistungsfähige sowie effiziente wasserdichte LED-Lampe zu entwerfen und zu bauen, um sie bei Nachttauchgängen einzusetzen. Des Weiteren soll sie ein OLED Display enthalten, um die verbleibende Akkuladung sowie Helligkeit und Temperatur anzuzeigen. Als Spielerei sollte ein Bluetooth Modul integriert werden. Die Steuerung der Lampe sollte über zwei Reedkontakte erfolgen; einer für heller bzw. an, einer für dunkler bzw. aus.
Hinweis: Notwendige Bilder und Grafiken sind in diesem Dokument enthalten, auf andere Verweise ich mit ihrem Dateinamen. Sie befinden sich im „Bilder“ Ordner.

## 2. Umsetzung
### 2.1 Leuchtmittel
Als Leuchtmittel setze ich [dieses](http://www.led-tech.de/de/High-Power-LEDs-Cree/CREE-Module/7-x-CREE-XM-L-U2-auf-Kupfer-Rundplatine-LT-1847_120_117.html?cross=1847) LED Modul der Firma der LED-Tech ein. Auf ihr befinden sich 7 CREE XM-L U2 LEDs. Die Wahl fiel auf dieses Modul, da es sich um moderne Emitter handelt, die bei hohem Lichtstrom eine gute Effizienz erreichen. Zudem kann die Abwärme über die Kupferplatine besser als bei Platinen aus anderen Materialien an das Lampengehäuse abgeführt werden.
Gebündelt wird das Licht mit [dieser](http://www.led-tech.de/de/High-Power-Zubehoer/Polymer-Optiken/CREE-7-Fach-Linse-12°-LT-1730_106_108.html) Optik, der mit dem schmalsten für diese Platine verfügbaren Abstrahlwinkel (12° Vollwinkel).
Unter Vollast emittiert die Platine bei einem Verbrauch von ca. 80 Watt bis zu 7200 Lumen. Da dies in etwa einem 350 Watt Baustrahler entspricht, erhielt die Tauchlampe den Namen **„Fish Blaster“**.  An dieser Stelle wurde deutlich, dass die Lampe dimmbar sein muss, um weder Mittaucher noch Lebewesen unter Wasser zu gefährden.

### 2.2 LED Treiber
Entsprechend habe ich mich für einen über PWM dimmbaren LED Treiber entschieden. Als Treiber kam zudem nur eine Step-Up Konstantstromquelle in Frage, da die LED Spannung mit bis zu 28V deutlich über der normaler Akkus liegt. Außerdem handelt es sich bei einer LED um einen Halbleiter, daher kann sich bei einer konstanten Spannung ein nicht genau vorhersagbarer (Bauteilabweichung), möglicherweise viel zu großer Strom einstellen. Deshalb werden Konstantstromquellen zur Ansteuerung von Power LEDs bevorzugt.
Zunächst entschied ich mich für den LED Treiber [„LED Senser V2“](http://pcb-components.de/index.php?page=shop.product_details&flypage=garden_flypage.tpl&product_id=110&category_id=7&option=com_virtuemart&Itemid=64) der Firma PCB Components. Für Testzwecke montierte ich das Leuchtmodul auf einen alten Kühlkörper, in das ich Gewinde an passenden Stellen gebohrt hatte. ![Kühlkörper](https://github.com/Fluepke/Tauchlampe/raw/master/Bilder/k%C3%BChlk%C3%B6rper.jpg)