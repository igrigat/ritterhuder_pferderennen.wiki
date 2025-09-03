Möglichkeiten, mehrere ATmega328 zu kombinieren
1. Master–Slave-Architektur (empfohlen)
Ein ATmega328 als Master → übernimmt Spiellogik, Punktestand, Anzeige, Licht.
Ein oder mehrere Slaves → übernehmen „dreckige“ Arbeit wie Motorsteuerung oder viele Sensorsignale.
Kommunikation:
I²C (nur 2 Leitungen: SDA/SCL, plus GND) → einfach, bis 127 Geräte adressierbar.
UART (seriell) → Punkt-zu-Punkt, für 2 Controller simpel.
SPI (schneller, braucht mehr Pins).
👉 Beispiel:
Slave A liest 12 IR-Sensoren, schickt Treffer an Master.
Slave B steuert 4 Motoren.
Master zeigt den Führenden an, schaltet Lichter/Sounds.
2. Paralleler Betrieb (ohne direkten Bus)
Jeder ATmega arbeitet für „seine“ Bahn komplett autark (Sensoren + Motor).
Eine „Siegermeldung“ (z. B. über einfachen digitalen Ausgang) geht an einen zentralen „Game Controller“.
Sehr robust, aber weniger flexibel bei Erweiterungen (z. B. Anzeige von Zwischenständen).
3. Hybrid
Zwei ATmega328:
MCU 1 (Sensor + Anzeige + Logik) → wertet alle 12 Lichtschranken aus, verwaltet Punkte & Sieg.
MCU 2 (Motoren) → bekommt nur Befehle wie „Bahn 2 +3 Schritte“ und kümmert sich um Stepper-Sequenzen.