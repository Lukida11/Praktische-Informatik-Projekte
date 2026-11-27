Ampelschaltung mit NRF24L01-Funkstrecke

Dieses Projekt ist eine Kreuzungsampel mit zwei Fahrzeugampeln (A und B) und je einer Fußgängerampel. Sie wird von einem Arduino gesteuert und lässt sich per Funk mit einer separaten Fernbedienung bedienen.

Funktionsweise: Die Ampeln schalten nach einer einstellbaren Zeit automatisch um. Der Wechsel läuft wie bei einer echten Ampel ab: Grün, Gelb, Rot, dann Rot+Gelb und Grün für die andere Richtung. Die Fußgängerampeln wechseln dabei passend mit. Die Phasenzeit (5 bis 120 Sekunden) wird mit einem Drehencoder eingestellt und mit einem Klick übernommen. Ein LC-Display zeigt die aktive Ampel und die Restzeit bis zum Wechsel an. Der Wechsel lässt sich außerdem vorzeitig per Taster am Board oder per Funk auslösen.

Funkstrecke: Ein zweiter Arduino dient als Fernbedienung. Er sendet über ein nRF24L01-Modul jeden Tastendruck an die Ampel. Zusätzlich schickt er jede Sekunde einen „Herzschlag“. Daran erkennt die Ampel, ob die Verbindung noch besteht. Fällt der Funk aus, läuft die Ampel zeitgesteuert weiter.

Erweiterung der Ausgänge: Weil der Arduino nicht genug freie Pins hat, hängt Ampel A an einem PCF8574-Portexpander (I2C). Display und Portexpander teilen sich den I2C-Bus.

Verwendete Bauteile: Arduino Nano (ATmega328P mit 16-MHz-Quarz), nRF24L01, PCF8574, LC-Display (I2C), Drehencoder, Taster, LEDs.

Was man dabei lernt: Funkkommunikation per SPI, I2C-Bus, zeitgesteuerte Abläufe mit millis() statt delay(), Flankenerkennung und Entprellung von Tastern, Zustandsautomaten sowie den Umgang mit Ausfällen der Verbindung.
