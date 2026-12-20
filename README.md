# Montage Band Factory I/O — Automatisierung paralleler Montagelinien (TIA Portal / FUP)

Ein Industrieautomatisierungsprojekt zur Steuerung von zwei identischen Förderbandlinien (**Blau** und **Grün**), die parallel in der virtuellen Umgebung **Factory I/O** arbeiten. Die Steuerungslogik wurde im **Siemens TIA Portal** in der Programmiersprache **FUP (Funktionsplan)** umgesetzt.

## 📌 Projektbeschreibung
Das System übernimmt den parallelen Transport, die mechanische Bearbeitung in CNC-Fertigungszentren, die Bauteilerkennung (Oberteil / Unterteil), die Sortierung sowie die automatische Montage der Baugruppen mittels Pick-and-Place-Manipulatoren.

* **SPS:** Siemens SIMATIC S7-300 (`CPU 314C-2 DP`, `6ES7 314-6CH04-0AB0`)
* **Ein-/Ausgabebaugruppen:** `DI 64x24VDC` und `DO 64x24VDC`
* **Programmiersprache:** FUP (Funktionsplan)
* **Entwicklungsumgebung:** Siemens TIA Portal
* **Simulation:** Factory I/O

---

## ⚙️ Funktionsablauf des Prozesses
Beide Linien (**`Bearbeitung Blau`** und **`Bearbeitung Grün`**) sind identisch aufgebaut und arbeiten unabhängig voneinander im Parallelbetrieb. Jede Linie besteht aus 6 Prozessschritten:

1. **Zuführung der Rohteile (`01Transportband vor Bearbeitung` — `FB1` / `FB8`):**
   * Start der Zuführbänder (`TB3007`, `TB3008` für die blaue Linie sowie die entsprechenden Bänder für die grüne Linie) bei aktiver Betriebsbereitschaft (`Betriebsbereit`) und quittiertem Not-Halt (`NotAusOK`).
   * Auslösen des Bearbeitungssignals über die negative Flanke (`N_TRIG`) des optischen Sensors vor dem Fertigungszentrum.
2. **Mechanische Bearbeitung (`02_Bearbeitung` — `FB3` / `FB10`):**
   * Ansteuerung des Fertigungszentrums (`FZ_3001_Start` / `FZ_4001_Start`) mit Impulsbildung über eine Ausschaltverzögerung (`TOF`).
3. **Weitertransport und Sortierung (`03_Weiterverarbeitung` — `FB4` / `FB11`):**
   * Erkennung von Oberteilen (`OT`) und Unterteilen (`UT`) durch Farbsensoren.
   * Ansteuerung des Schwenkarm-Sortierers (`Sorter_Arm_3001` / `4001`), der Ober- und Unterteile auf getrennte Förderstränge verteilt.
   * Fixierung der Bauteile durch pneumatische Positionierer (`POS3001_Klemmen` / `POS3002_Klemmen`) im Montagebereich.
4. **Automatische Montage (`04_Zusammenbau` — `FB5` / `FB12`):**
   * Steuerung des zweiachsigen Pick-and-Place-Roboters (`PAP3001` / `PAP4001`): Bewegung entlang der `X`- und `Z`-Achse, Ansaugen des Oberteils mit dem Vakuumgreifer (`Greifer`), Umsetzen und Aufsetzen auf das Unterteil.
   * Überwachung der Grundstellung (`Grundstellung Roboter`) nach Zyklusende und Freigabe des fertigen Produkts zum Weitertransport.
5. **Weitergabe der Fertigteile (`05_Weitergabe` — `FB6` / `FB13`) und Bauteilauswahl (`06_Auswahl OT_UT` — `FB7` / `FB14`):**
   * Synchronisation der nachfolgenden Förderbandabschnitte und Erfassung der Stückzahlen im Lager.

---

## 🏗 Programmstruktur im TIA Portal
* **`Main [OB1]`** — Zyklischer Organisationsbaustein, der nacheinander die Funktionsbausteine der blauen Linie (`FB1, FB3–FB7`), der grünen Linie (`FB8, FB10–FB14`) sowie den Baustein für die Betriebsartensteuerung (`FB2`) aufruft.
* **`Bedienung / 00_Startbedingungen_2 [FB2]`** — Auswertung von Hauptschalter (`S0_HS`), Not-Halt (`S1_Not_Halt`), `START`-/`STOP`-Tastern, Ansteuerung der Meldesäule (Rot/Gelb/Grün), 10-sekündige Anfahrwarnung (Sirene + Rundumleuchte) vor dem Anlagenstart sowie Taktung der Teile-Emitter (`Emitter_1 Blau`, `Emitter_2 Grün`).
* **Variablentabellen (`PLC-Variablen`):**
  * `Betriebsart` — Bedienelemente, Meldeleuchten, Systemmerker (`Takt_1Hz`) und Stückzahlzähler (`Anzeige_Anzahl_Teile_BL`, `Anzeige_Anzahl_Teile_GN`).
  * `Montage` — Bandsensoren (`B3001–B4018`), Bandantriebe (`TB3001–TB4008`), Positionierer, Pick-and-Place-Achsen sowie Bearbeitungszeiten (`FZ_3001_Bearbeitungszeit`, `FZ_4001_Bearbeitungszeit`).
  * `Standard-Variablentabelle` — Interne Merker, Freigabesignale (`Freigabe_Zusammenbau`) und Schrittkettenzustände.

---

## 🔌 Ein- und Ausgangsbelegung (I/O Mapping)

### 1. Bedienpult und Signalisierung (`Betriebsart`)

| **Adresse** | **Symbolischer Name** | **Datentyp** | **Beschreibung** |
|---|---|---|---|
| `%E0.0` | `S0_HS` | Bool | Hauptschalter (0 = Aus, 1 = Ein) |
| `%E0.1` | `S1_Not_Halt` | Bool | Not-Halt (Öffner / NC) |
| `%E0.2` | `S2_START` | Bool | Taster START (Schließer / NO) |
| `%E0.3` | `S3_STOP` | Bool | Taster STOP (Öffner / NC) |
| `%E1.7` | `Factory_IO_RUN` | Bool | Rückmeldung: Factory I/O Simulation läuft |
| `%A0.0` | `P1_MS_RT` | Bool | Meldesäule Rot |
| `%A0.1` | `P2_MS_GE` | Bool | Meldesäule Gelb |
| `%A0.2` | `P3_MS_GN` | Bool | Meldesäule Grün |
| `%A0.3` | `P10_START` | Bool | Grüne Meldeleuchte im START-Taster |
| `%A0.4` | `P11_STOP` | Bool | Gelbe Meldeleuchte im STOP-Taster |
| `%A0.6` | `P12_Anfahrwarnung` | Bool | Rundumleuchte Anfahrwarnung |
| `%A0.7` | `P13_Sirene` | Bool | Akustische Sirene |

### 2. Parallele Montagelinien (`Montage`)
Beide Linien besitzen eine symmetrische Adressierung: Die **blaue Linie** belegt die Eingangsbytes `%E2.0–%E5.7` und Ausgangsbytes `%A2.0–%A4.7`, die **grüne Linie** entsprechend `%E6.0–%E9.7` und `%A5.0–%A7.7`.

#### Sensoren (Digitale und analoge Eingänge)

| **Linie Blau** | **Linie Grün** | **Sensor (Blau / Grün)** | **Funktion** |
|---|---|---|---|
| `%E2.0` | `%E6.0` | `B3001_TB3001` / `B4001_TB4001` | Transportband 1 Ende (NC) |
| `%E2.1` | `%E6.1` | `B3002_TB3001` / `B4002_TB4001` | Teil nach Positionierer (NC) |
| `%E2.2` | `%E6.2` | `B3003_Teil_vor_POS` / `B4003_Teil_vor_POS` | Teil vor Positionierer (NC) |
| `%E2.3` | `%E6.3` | `B3004_TB3001` / `B4004_TB4001` | Transportband 1 Anfang (NC) |
| `%E2.4` | `%E6.4` | `B3005_TB3002` / `B4005_TB4002` | Transportband 2 Ende (NC) |
| `%E2.5` | `%E6.5` | `B3006_TB3006` / `B4006_TB4006` | Teil vor Schwenkarm-Sortierer (NC) |
| `%E2.6` | `%E6.6` | `B3007_UT_BL` / `B4007_UT_GN` | Farbsensor: Unterteil (`UT`) erkannt |
| `%E2.7` | `%E6.7` | `B3008_OT_BL` / `B4008_OT_GN` | Farbsensor: Oberteil (`OT`) erkannt |
| `%E3.0` | `%E7.0` | `B3009_TB3006` / `B4009_TB4006` | Transportband 6 Anfang (NC) |
| `%E3.1` | `%E7.1` | `B3010_TB3007` / `B4010_TB4007` | Transportband 7 Ende (NC) |
| `%E3.2` | `%E7.2` | `B3011_TB3007` / `B4011_TB4007` | Transportband 7 Anfang (NC) |
| `%E3.3` | `%E7.3` | `B3012_TB3008` / `B4012_TB4008` | Transportband 8 Ende (NC) |
| `%E3.4` | `%E7.4` | `B3013_TB3008` / `B4013_TB4008` | Transportband 8 Anfang (NC) |
| `%E3.5` | `%E7.5` | `B3014_TB3005` / `B4014_TB4005` | Transportband 5 Anfang (NC) |
| `%E3.6` | `%E7.6` | `B3015_TB3005` / `B4015_TB4005` | Transportband 5 Ende |
| `%E3.7` | `%E7.7` | `B3016_TB3004` / `B4016_TB4004` | Transportband 4 Anfang |
| `%E4.0` | `%E8.0` | `B3017_Teil_vor_POS` / `B4017_Teil_vor_POS` | Teil vor Positionierer 2 (NC) |
| `%E4.1` | `%E8.1` | `B3018_TB3004` / `B4018_TB4004` | Transportband 4 Ende (NC) |
| `%E4.2` | `%E8.2` | `B3030_POS3001_gelemmt` / `B4030_POS4001_gelemmt` | Rückmeldung Positionierer 1 geklemmt |
| `%E4.3` | `%E8.3` | `B3031_POS3001_Heben_Senken` / `B4031_POS4001_Heben_Senken` | Rückmeldung Positionierer 1 Bewegung |
| `%E4.4` | `%E8.4` | `B3040_POS3002_geklemmt` / `B4040_POS4002_geklemmt` | Rückmeldung Positionierer 2 geklemmt |
| `%E4.5` | `%E8.5` | `B3041_POS3002_Heben_Senken` / `B4041_POS4002_Heben_Senken` | Rückmeldung Positionierer 2 Bewegung |
| `%E5.0` | `%E9.0` | `B3050_PAP3001_RM_X` / `B4050_PAP4001_RM_X` | Rückmeldung Pick-and-Place: X-Achse aktiv |
| `%E5.1` | `%E9.1` | `B1051_PAP3001_RM_Z` / `B4051_PAP4001_RM_Z` | Rückmeldung Pick-and-Place: Z-Achse aktiv |
| `%E5.2` | `%E9.2` | `B3052_PAP3001_Teil_erkannt` / `B4052_PAP4001_Teil_erkannt` | Teil am Vakuumgreifer erkannt |
| `%E5.3` | `%E9.3` | `B3070_FZ_3001_Busy` / `B4070_FZ_4001_Busy` | Fertigungszentrum belegt (`Busy`) |
| `%E5.4` | `%E9.4` | `B3071_FZ_3001_Error` / `B4071_FZ_4001_Error` | Störung Fertigungszentrum (`Error`) |
| `%E5.5` | `%E9.5` | `B3072_FZ_Tür_offen` / `B4072_FZ_4001_Tür_offen` | Schutztür Fertigungszentrum geöffnet |
| `%EW20` | `%EW22` | `FZ_3001_Bearbeitungszeit` / `FZ_4001_Bearbeitungszeit` | Bearbeitungszeit (`INT`) |

#### Aktoren (Digitale Ausgänge)

| **Linie Blau** | **Linie Grün** | **Aktor (Blau / Grün)** | **Funktion** |
|---|---|---|---|
| `%A2.0–%A2.7` | `%A5.0–%A5.7` | `TB3001–TB3008` / `TB4001–TB4008` | Antriebe der Transportbänder 1–8 |
| `%A3.0` | `%A6.0` | `FZ_3001_Start` / `FZ_4001_Start` | Fertigungszentrum Start |
| `%A3.1` | `%A6.1` | `FZ_3001_Stop` / `FZ_4001_Stop` | Fertigungszentrum Stop |
| `%A3.2` | `%A6.2` | `FZ_3001_OT_UT` / `FZ_4001_OT_UT` | Bearbeitungsprogramm (`0` = UT, `1` = OT) |
| `%A3.3` | `%A6.3` | `Sorter_Arm_3001_schwenken` / `Sorter_Arm_4001_schwenken` | Sortierarm schwenken |
| `%A3.4` | `%A6.4` | `Sorter_Arm_3001_Band_V` / `Sorter_Arm_4001_Band_V` | Sortierband Vorwärtslauf |
| `%A3.5` | `%A6.5` | `Sorter_Arm_3001_Band_R` / `Sorter_Arm_4001_Band_R` | Sortierband Rückwärtslauf |
| `%A3.6` | `%A6.6` | `POS3001_Klemmen` / `POS4001_Klemmen` | Positionierer 1 Klemmen |
| `%A3.7` | `%A6.7` | `POS3001_Heben` / `POS4001_Heben` | Positionierer 1 Heben |
| `%A4.0` | `%A7.0` | `POS3002_Klemmen` / `POS4002_Klemmen` | Positionierer 2 Klemmen |
| `%A4.1` | `%A7.1` | `POS3002_Heben` / `POS4002_Heben` | Positionierer 2 Heben |
| `%A4.2` | `%A7.2` | `PAP3001_X` / `PAP4001_X` | Pick-and-Place: X-Achse verfahren |
| `%A4.3` | `%A7.3` | `PAP3001_Z` / `PAP4001_Z` | Pick-and-Place: Z-Achse verfahren |
| `%A4.4` | `%A7.4` | `PAP3001_Greifer` / `PAP4001_Greifer` | Pick-and-Place: Vakuumgreifer aktivieren |
| `%A4.5` | `%A7.5` | `STOP_3001` / `STOP4001` | Vereinzeler / Stopper am Band |
| `%A4.7` | `%A7.7` | `Emitter_1` / `Emitter_2` | Teile-Emitter (Zuführung neuer Rohteile) |

---

## 🚀 Schnellstart
1. Öffnen Sie das Projekt `Montage_Band_Factory_IO_FUP` im **Siemens TIA Portal**.
2. Laden Sie die Hardwarekonfiguration und das SPS-Programm in **S7-PLCSIM** (oder auf eine reale `CPU 314C-2 DP`).
3. Starten Sie die zugehörige Szene in Factory I/O und verbinden Sie den Siemens S7-PLCSIM-Treiber.
4. Schalten Sie den Hauptschalter (S0_HS) auf „1“ und betätigen Sie den Taster START (S2_START) — nach Ablauf der 10-sekündigen akustischen und optischen Anfahrwarnung nehmen beide Linien den Automatikbetrieb auf.
