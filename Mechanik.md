# Roll-a-Ball Derby – Mechanik-Konzepte

Für das Roll-a-Ball-Derby mit 4 Bahnen, festen Start-/Endpunkten und Schrittmotoren gibt es mehrere mechanische Ansätze.

---

## 1️⃣ Grundidee

* 4 Bahnen nebeneinander
* Pferde bewegen sich linear vorwärts
* Start- und Endpunkt fix
* Antrieb über 28BYJ-48 + ULN2003

Mechanik lässt sich über Linearbewegung oder Umlenkrollen realisieren.

---

## 2️⃣ Mögliche Mechaniken

### Option A: Zahnriemen / Timing Belt

**Prinzip:**

* Wagen/Pferd auf Zahnriemen
* Schrittmotor dreht Riemenscheibe → Wagen bewegt sich linear

**Vorteile:**

* Feste Start-/Endpunkte möglich (Endschalter oder IR-Lichtschranken)
* Präzise Bewegung, kein Abrutschen
* Mehrere Bahnen einfach

**Material:**

* GT2- oder MXL-Zahnriemen
* Riemenscheiben (Pulley)
* Schlitten/Wagen auf Schiene (Linearschiene oder kleine Rollen auf Alu-Profil)

**Tipps:**

* Schrittmotor direkt mit Riemenscheibe koppeln
* Riemen straff spannen
* Endposition über IR-Lichtschranke oder Stopper

---

### Option B: Linearschiene mit Zahnradantrieb

**Prinzip:**

* Wagen fährt auf Linearschiene
* Schrittmotor treibt Zahnrad / Ritzel → Zahnleiste unter Wagen bewegt ihn

**Vorteile:**

* Sehr stabil und präzise
* Kein Rutschen
* Ideal für größere Wagen/Pferde

**Nachteile:**

* Aufbau aufwändiger
* Zahnleiste muss sauber ausgerichtet sein

**Material:**

* Zahnleiste 2–3 mm Modul
* Schrittmotor mit passendem Ritzel
* Linearschiene aus Alu oder Kunststoff

---

### Option C: Rollenbahn / Kurvenbahn (klassisches Roll-a-Ball)

**Prinzip:**

* Pferd sitzt auf Rollen
* Schrittmotor dreht Rollen → Pferd bewegt sich
* Start-/Endpunkte durch Stopper oder Lichtschranken

**Vorteile:**

* Einfacher Aufbau
* Motor unter der Bahn montierbar

**Nachteile:**

* Reibung und Abrutschen möglich
* Weniger präzise
* Eher für leichte Wagen geeignet

---

## 3️⃣ Empfehlung

* **Zahnriemen-Option** für präzise Bewegung und feste Start-/Endpunkte
* Ein Wagen pro Pferd auf **Alu-Profil oder 3D-gedruckter Schiene**
* Schrittmotor pro Bahn über Riemenscheibe
* **Start-/Endpunkt:** IR-Sensoren oder mechanische Stopper
* Optional: Puffer am Ende für sanftes Anhalten

---

## 4️⃣ Praktische Umsetzung

1. **Bahnlänge:** z. B. 1 m → Schrittmotor 28BYJ-48 (4096 Schritte/Umlauf) ausreichend
2. **Riemenscheibenverhältnis:** Kleine Pulley am Motor → größere am Wagen → Geschwindigkeit steuerbar
3. **Bahnführung:** U-förmige Profile oder 3D-gedruckte Schienen → Wagen läuft sauber
4. **Endanschlag:** Physisch + Lichtschranke → Rennende genau erfassbar
5. **Pferd:** Leichter Kunststoff-Wagen, ggf. magnetisch fixiert auf Schiene
