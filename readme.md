# Dual Temperatur Sensor

USBTempLogger er en STM32-baseret temperaturmåler og datalogger udviklet til måling af temperatur via termoelementer. Systemet anvender op til fire MAX6675 eller MAX31855 termoelement-interfacekredse, viser temperaturen på et SSD1306 OLED-display og sender måledata til en PC via USB CDC som JSON-data.

---

# Funktioner

* STM32L072KZ mikrocontroller
* USB CDC (Virtual COM Port)
* Op til 4 termoelementindgange
* Understøtter:

  * MAX6675
  * MAX31855
* SSD1306 OLED-display
* Relæstyring med hysterese
* JSON-output via USB
* Udviklet i STM32CubeIDE

---

# Hardware

## Mikrocontroller

* STM32L072KZT6

## Temperaturmåling

Følgende sensortyper understøttes:

### MAX6675

* K-type termoelement
* Temperaturmåling op til ca. 1024°C
* SPI interface

### MAX31855

* K-type termoelement
* Højere opløsning
* Fejldetektering:

  * Open Circuit
  * Short to GND
  * Short to VCC

Valg foretages i `main.c`.

```c
//#define max31855
```

Når linjen er udkommenteret anvendes MAX6675.

---

## OLED Display

SSD1306 OLED display via I²C.

Viser:

* Aktuel temperatur
* Varmeindikator (*)

Eksempel:

```
625.3C      *
```

---

## Relæudgang

Relæet anvendes til simpel temperaturregulering.

### Hysterese

| Temperatur | Relæ |
| ---------- | ---- |
| < 580°C    | ON   |
| > 600°C    | OFF  |

Implementeret i:

```c
void Heat(void)
```

---

# Projektstruktur

```text
USBTempLogger/
│
├── Core/
│   ├── Inc/
│   │   ├── main.h
│   │   ├── ssd1306.h
│   │   └── ...
│   │
│   ├── Src/
│   │   ├── main.c
│   │   ├── max6675.c
│   │   ├── max31855.c
│   │   └── ...
│   │
│   └── Startup/
│
├── Drivers/
│
├── Middlewares/
│   └── STM32_USB_Device_Library/
│
└── USB_DEVICE/
```

---

# Sensorforbindelser

Der anvendes fælles SPI-bus.

Hver sensor har sin egen Chip Select.

| Sensor   | Chip Select |
| -------- | ----------- |
| Sensor 1 | CS1         |
| Sensor 2 | CS2         |
| Sensor 3 | CS3         |
| Sensor 4 | CS4         |

SPI ben:

* SCK
* MISO

MAX6675 og MAX31855 kræver ikke MOSI.

---

# USB Kommunikation

Enheden optræder som en virtuel COM-port.

Data udsendes periodisk som JSON.

Eksempel:

```json
{
  "temp1": 25.12,
  "temp2": 623.50,
  "temp3": 24.85,
  "temp4": 24.91
}
```

Transmission sker via:

```c
CDC_Transmit_FS()
```

Opdateringsperiode:

```c
HAL_Delay(300);
```

≈ 3 opdateringer pr. sekund.

---

# Temperaturmåling

## MAX6675

Temperaturen læses via:

```c
float max6675_readTemp(int sensor);
```

Intern proces:

1. Sensor vælges via CS
2. 16 bit læses via SPI
3. Data konverteres til °C
4. Temperatur returneres

---

## MAX31855

Temperaturen læses via:

```c
float max31855_readTemp(int sensor);
```

Fejlstatus overvåges:

```c
OpenCircuit
Short2Gnd
Short2Vcc
Fault
```

---

# OLED Display

Displayopdatering udføres via:

```c
DisplayData();
```

Viser:

* Temperatur fra kanal 0
* Relæstatus

---

# Software Flow

```text
Start
  │
  ├─ Initialisering
  │    ├─ GPIO
  │    ├─ SPI
  │    ├─ I2C
  │    ├─ USB CDC
  │    └─ OLED
  │
  ├─ Læs temperatur
  │
  ├─ Regulér relæ
  │
  ├─ Opdater display
  │
  ├─ Send JSON via USB
  │
  └─ Vent 300 ms
       │
       └─ Gentag
```

---

# Bygning

## Krav

* STM32CubeIDE
* STM32CubeMX
* STM32L0 HAL Drivers

## Import af projekt

1. Start STM32CubeIDE
2. File → Import
3. Existing Projects into Workspace
4. Vælg projektmappen
5. Build Project

---

# Kompilering

Build:

```text
Project → Build Project
```

Firmware genereres som:

```text
Debug/TempLogger.elf
Debug/TempLogger.bin
```

---

# Kendte begrænsninger

* Kun temperatur[0] anvendes aktivt i den nuværende firmware.
* Kode til aflæsning af alle fire kanaler findes men er udkommenteret.
* Ingen fejlhåndtering ved USB-overløb.
* Ingen datalogning til intern flash eller SD-kort.
* MAX31855 fejltilstande rapporteres endnu ikke via USB.

---

# Fremtidige forbedringer

* Aflæsning af alle 2 sensorer
* USB kommando-interface
* SCPI interface
* Konfigurerbare temperaturgrænser
* Kalibreringsfunktion
* PC GUI til overvågning

---

# Licens

Projektet benytter STM32 HAL og STM32 USB Device Library fra STMicroelectronics.

Se de respektive licensfiler i ST-pakkerne for detaljer.

SCPI
Kan tage udgangspunkt i:
https://github.com/Jana-Marie/stm32g4xx_usb_cdc/tree/main

Andre scpi interface
Arduino:
https://github.com/Vrekrer/Vrekrer_scpi_parser
