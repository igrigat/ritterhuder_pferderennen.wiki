
# Roll‑a‑Ball Derby — Blockdiagramm
**Architektur:** 4 × (ATmega328 pro Bahn) → Master (Anzeige + Lichter)

---

## 1) Gesamtübersicht (ASCII‑Blockdiagramm)

```

\[Power 5V]-----------------------------------------------+
|
+----------------+    +----------------+    +----------------+    +----------------+
\| Bahn 1 MCU     |    | Bahn 2 MCU     |    | Bahn 3 MCU     |    | Bahn 4 MCU     |
\| (ATmega328)    |    | (ATmega328)    |    | (ATmega328)    |    | (ATmega328)    |
\|                |    |                |    |                |    |                |
\| IR L1 L2 L3    |    | IR L1 L2 L3    |    | IR L1 L2 L3    |    | IR L1 L2 L3    |
\| Motor IN1..IN4 |    | Motor IN1..IN4 |    | Motor IN1..IN4 |    | Motor IN1..IN4 |
\| GOAL\_OUT -----+----+ GOAL\_OUT -----+----+ GOAL\_OUT -----+----+ GOAL\_OUT -----+---> to Master
+----------------+    +----------------+    +----------------+    +----------------+
|
+------------------------+------------------------+
\| Master MCU (Mega / ESP32)                     |
\| - liest 4 GOAL\_IN (digital)                   |
\| - optional: I2C zur Abfrage von Zwischenst.   |
\| - 7‑Segment (TM1637)                          |
\| - Neopixel / MOSFET LED Strips                |
+-----------------------------------------------+

```

---

## 2) Per‑Bahn Pin‑Vorschlag (ATmega328)
- **IR Sensoren (3)**: digitale Pins (z. B. D2, D3, D4)
  - Eingangsmodus: `INPUT_PULLUP` (IR-Module liefern oft LOW bei Unterbrechung)
- **Motor (28BYJ‑48 + ULN2003)**: 4× GPIO zur ULN2003 IN1..IN4 (z. B. D5..D8)
- **GOAL_OUT**: 1× Digital‑Out (aktive HIGH wenn Ziel erreicht) (z. B. D9)
- **Optional I2C**: SDA (A4), SCL (A5) — wenn du Messergebnisse/Zwischenstände via Bus senden willst
- **GND & 5V**: gemeinsame Versorgung

**Beispiel (Bahn 1):**
- D2 = IR_LOW
- D3 = IR_MID
- D4 = IR_HIGH
- D5..D8 = Motor IN1..IN4
- D9 = GOAL_OUT
- A4/A5 = SDA/SCL (nur falls I2C gewünscht)

---

## 3) Master Pin‑Vorschlag
- **GOAL_IN[1..4]**: 4× digitale Eingänge (z. B. D22..D25 auf Mega) mit Pull‑Down/Up je nach Logik
- **TM1637**: CLK, DIO (2 Pins)
- **Neopixel**: 1 Pin (z. B. D5) + 1000 µF Elko am Strip‑Eingang + 330 Ω Seriell
- **Power OK / Reset Bus**: optionales Steuer‑Out zum Reset aller Slaves

---

## 4) Steckverbinder & Kabelvorschlag (pro Bahn)
- **IR‑Bundle (3‑Pin JST)**: VCC, GND, OUT (je IR‑Sensor) → besser: 3× JST 3‑Pin oder 1× 6‑Pin (VCC,GND,OUT1,OUT2,OUT3)
- **Motor (4‑Pin JST)**: IN1, IN2, IN3, IN4 (GND und +5V nicht über ULN, Motorversorgung getrennt/zusammenführen)
- **GOAL (2‑Pin)**: Signal, GND (oder 3‑Pin wenn VCC nötig)

Vorteil: modulares Stecken/Abziehen, saubere Verkabelung.

---

## 5) Kommunikation: einfache vs. erweiterte Variante
- **Einfache (empfohlen als Start)**
  - Jede Bahn legt `GOAL_OUT` HIGH, wenn Ziel erreicht.
  - Master liest die vier Linien; die erste HIGH ist Sieger.
  - Optional: Master liest zusätzlich `IM_READY` / `ERROR` Leitungen.

- **Erweiterte (I2C)**
  - Jeder Bahn‑MCU ist I2C‑Slave (Adresse 0x10, 0x11, 0x12, 0x13).
  - Master pollt regelmäßig (z. B. 5×/s) die Register: `{lane_id, steps, motorPos, raceState}`.
  - Vorteil: Master kann führende Bahn jederzeit anzeigen, Statistik sammeln.

Hinweis: bei I2C auf Pull‑Ups (4.7k) an SDA/SCL achten und gemeinsame GND.

---

## 6) Stromversorgung & Schutz
- **5 V Netzteil (zentrale Versorgung)**, Nennstrom abhängig von Motoren + LEDs.
  - 4 × 28BYJ‑48 gleichzeitig: ~1 A (je nach Last). Addiere Neopixel (max ~60mA/LED bei Weiß), Logik ~200‑300 mA.
  - Empfehlung: 5 V, 5 A Netzteil (oder 2 separierte 5 V Versorgungen: Motor + Logik/LED).
- **Gemeinsame Masse (GND)** zwischen allen MCUs, ULN2003‑Boards, LED‑Strips und Master.
- **Sicherung** am Netzteil (2–5 A) und kleine Sicherungen pro Bahn optional.
- **Drossel / Elko**: 1000 µF / 6.3 V bei Neopixel, 100 µF nahe ULN2003.

---

## 7) Software‑Flows (Kurzversion)

### Bahn‑MCU (per Lane)
1. Initialisierung (Pins, Debounce Werte, Startposition homing optional)
2. IR‑Interrupt / Polling → bei Flanke: addiere `stepBudget += stepsForZone`.
3. Motor‑Tick (nicht‑blockierend): wenn `stepBudget>0` → gib Sequenz an ULN2003 (Halbschritt), dekrementiere Budget, update `motorPos`.
4. Wenn `motorPos >= TARGET` → setze `GOAL_OUT = HIGH` und optionally sende I2C Event.

### Master
1. Warte auf `GOAL_IN` HIGH → registriere Sieger (erste Flanke)
2. Optional: poll I2C für Live‑Ranking → zeige führende Bahn auf TM1637
3. Trigger LED/Sound, Reset‑Option, Anzeige des Gewinners

---

## 8) Praktische Tipps / Stolperfallen
- **Entprellung**: IR‑Module können mehrfach triggern — implementiere Debounce (50–150 ms).
- **Störungen**: Motor‑Schaltartefakte brauchen gute GND‑Sternverteilung und Kondensatoren.
- **ULN2003 Masse**: ULN ist Open‑Collector → motorseitige Versorgung an +5 V; ULN GND zum System‑GND.
- **Homing**: Baue am Start eine Referenz‑IR, damit du Positionen nach Restart rekonstruieren kannst.
- **Testweise**: Entwickle und teste 1 Bahn komplett, dann skaliere auf 4.

---

```
