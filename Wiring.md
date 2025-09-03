# Roll-a-Ball Derby – Wiring Diagramm

## 1) Eine Bahn (ATmega328 + 3× IR + ULN2003 + 28BYJ-48)

Pins pro Bahn (Beispiel):

* D2 = IR\_LOW
* D3 = IR\_MID
* D4 = IR\_HIGH
* D5 = Motor IN1
* D6 = Motor IN2
* D7 = Motor IN3
* D8 = Motor IN4
* D9 = GOAL\_OUT (Signal an Master)
* A4 = SDA (optional I2C)
* A5 = SCL (optional I2C)

```plaintext
                +--------------------+
                |   ATmega328 (Slave)|
                |                    |
   IR_LOW  ---> | D2                 |
   IR_MID  ---> | D3                 |
   IR_HIGH ---> | D4                 |
                |                    |
 Motor IN1 ---> | D5                 |
 Motor IN2 ---> | D6                 |---+--> [ULN2003] --> [28BYJ-48 Motor]
 Motor IN3 ---> | D7                 |   |
 Motor IN4 ---> | D8                 |   |
                |                    |   |
 GOAL_OUT  ---> | D9 --------------- +--- Signal zu Master
                |                    |
 SDA       <--> | A4 (I2C, optional) |
 SCL       <--> | A5 (I2C, optional) |
                |                    |
 VCC 5V   ------+--------------------+
 GND      ------+--------------------+
```

Hinweis: IR-Module liefern oft aktives LOW; ggf. `INPUT_PULLUP` nutzen.

---

## 2) ULN2003 + Motor

```plaintext
[ATmega328 D5..D8] ---> [ULN2003 IN1..IN4]
                        [ULN2003 OUT1..OUT4] ---> Motorspulen
[+5V] ----------------> Motor VCC
[GND shared] ---------> ULN2003 GND & Motor GND
```

Hinweis: ULN2003 Open-Collector; GND muss mit ATmega verbunden sein.

---

## 3) Master MCU (Arduino Mega / ESP32)

```plaintext
                     +--------------------------------+
                     |          Master MCU            |
                     |                                |
 GOAL_IN1 <----------+ D22                            |
 GOAL_IN2 <----------+ D23                            |
 GOAL_IN3 <----------+ D24                            |
 GOAL_IN4 <----------+ D25                            |
                     |                                |
 7-Segment TM1637 --> D26 (CLK), D27 (DIO)            |
 Neopixel Strip ----> D28                             |
                     |                                |
 SDA <--------------> A4  (optional, wenn I2C aktiv)  |
 SCL <--------------> A5                              |
                     +--------------------------------+
```

---

## 4) Gesamtübersicht

```plaintext
[5V Netzteil 5A]
      |
      +--> Bahn 1 ATmega328 + IR + Motor (ULN2003)
      +--> Bahn 2 ATmega328 + IR + Motor (ULN2003)
      +--> Bahn 3 ATmega328 + IR + Motor (ULN2003)
      +--> Bahn 4 ATmega328 + IR + Motor (ULN2003)
      +--> Master MCU (Mega/ESP32) + 7-Segment + LED
      |
     [GND überall gemeinsam!]
```

---

## 5) Steckverbinder & Kabelvorschlag (pro Bahn)

* IR-Bundle: 3× JST 3-Pin (VCC, GND, OUT) oder 1× 6-Pin (VCC,GND,OUT1,OUT2,OUT3)
* Motor: 4-Pin JST für IN1..IN4
* GOAL: 2-Pin Signal/GND zum Master
* Gutes, abgeschirmtes Kabel bei längeren Strecken empfohlen

---

## 6) Stromversorgung & Sicherungen

* 5 V / 5 A Netzteil (oder 2 getrennte 5 V: Motoren & Logik/LED)
* Sicherung: 2–5 A am Netzteil
* Kondensatoren: 1000µF/6.3V nahe Neopixel, 100µF nahe ULN2003-Boards
* Gemeinsame Masse (GND) für alle MCUs und Motor-Boards

---

## 7) Software- und elektrische Hinweise

* Debounce IR: 50–150 ms
* Entstörung: Motor-Störungen → Kondensatoren, sternförmige GND-Verkabelung
* Homing: Referenz-IR am Start
* Test: zuerst eine Bahn komplett testen
* Pull-Ups: I2C benötigt 4.7k Pull-Ups; IR mit `INPUT_PULLUP` bei aktiv LOW
