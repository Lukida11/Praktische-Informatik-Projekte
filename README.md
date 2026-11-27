Dieses Projekt ist eine Kreuzungsampel mit zwei Fahrzeugampeln (A und B) und je einer Fußgängerampel. Sie wird von einem Arduino gesteuert und lässt sich per Funk mit einer separaten Fernbedienung bedienen.

Funktionsweise: Die Ampeln schalten nach einer einstellbaren Zeit automatisch um. Der Wechsel läuft wie bei einer echten Ampel ab: Grün, Gelb, Rot, dann Rot+Gelb und Grün für die andere Richtung. Die Fußgängerampeln wechseln dabei passend mit. Die Phasenzeit (5 bis 120 Sekunden) wird mit einem Drehencoder eingestellt und mit einem Klick übernommen. Ein LC-Display zeigt die aktive Ampel und die Restzeit bis zum Wechsel an. Der Wechsel lässt sich außerdem vorzeitig per Taster am Board oder per Funk auslösen.

Funkstrecke: Ein zweiter Arduino dient als Fernbedienung. Er sendet über ein nRF24L01-Modul jeden Tastendruck an die Ampel. Zusätzlich schickt er jede Sekunde einen „Herzschlag“. Daran erkennt die Ampel, ob die Verbindung noch besteht. Fällt der Funk aus, läuft die Ampel zeitgesteuert weiter.

Erweiterung der Ausgänge: Weil der Arduino nicht genug freie Pins hat, hängt Ampel A an einem PCF8574-Portexpander (I2C). Display und Portexpander teilen sich den I2C-Bus.

Verwendete Bauteile: Arduino Nano (ATmega328P mit 16-MHz-Quarz), nRF24L01, PCF8574, LC-Display (I2C), Drehencoder, Taster, LEDs.

Was man dabei lernt: Funkkommunikation per SPI, I2C-Bus, zeitgesteuerte Abläufe mit millis() statt delay(), Flankenerkennung und Entprellung von Tastern, Zustandsautomaten sowie den Umgang mit Ausfällen der Verbindung.


<img width="768" height="1024" alt="WhatsApp Image 2026-11-27 at 12 23 02 PM" src="https://github.com/user-attachments/assets/228b91cb-a9d0-4048-9ff4-46e54af890a6" />
<img width="768" height="1024" alt="WhatsApp Image 2026-11-27 at 12 23 05 PM" src="https://github.com/user-attachments/assets/f79133d9-43ff-49fc-b07d-dd2bdf1d6c23" />
<img width="768" height="1024" alt="WhatsApp Image 2026-11-27 at 12 23 04 PM" src="https://github.com/user-attachments/assets/09cd3461-37c3-48ad-81ba-0358c9bdc450" />
<img width="1024" height="768" alt="WhatsApp Image 2026-11-27 at 12 23 03 PM" src="https://github.com/user-attachments/assets/62d40f0d-a2a8-494c-92d8-fb5439e892a8" />
