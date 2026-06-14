# Dual Temperatur Sensor

USBTempLogger er en STM32-baseret temperaturmåler og datalogger udviklet til måling af temperatur med K-type termoelementer. Den aktuelle firmware er konfigureret til MAX31855, læser 2 aktive sensorkanaler og sender måledata til en PC via USB CDC som JSON-data.

---

# Funktioner

* STM32L072KZ mikrocontroller
* USB CDC (Virtual COM Port)
* 2 aktive termoelementindgange i den aktuelle firmware
* Hardwareforberedt til op til 4 Chip Select-linjer
* Understøtter:

  * [MAX31855](https://www.analog.com/en/products/max31855.html)
  * [MAX6675](https://www.analog.com/en/products/max6675.html)
* SSD1306 OLED-display kan aktiveres med compile-time define
* JSON-output via USB
* Udviklet i STM32CubeIDE
* SCPI understøttelse
---

# Hardware

## Mikrocontroller

* STM32L072KZT6

## Temperaturmåling

Følgende sensortyper understøttes i koden:

### MAX31855

* K-type termoelement-interface med cold-junction compensation
* SPI-kompatibelt read-only interface
* Opløsning: 0,25 °C
* Måleområde afhænger af termoelementtype; for K-type angiver databladet målinger fra -270 °C til +1800 °C
* Typisk anvendt nøjagtighedsområde for K-type: ±2 °C fra -200 °C til +700 °C
* Fejldetektering:

  * Open Circuit
  * Short to GND
  * Short to VCC

Datablad / produktside: <https://www.analog.com/en/products/max31855.html>

### MAX6675

* K-type termoelement-interface med cold-junction compensation
* SPI-kompatibelt read-only interface
* Opløsning: 0,25 °C
* Måleområde: 0 °C til +1024 °C
* Databladet angiver termoelement-nøjagtighed på 8 LSB fra 0 °C til +700 °C, svarende til ca. ±2 °C ved 0,25 °C/LSB

Datablad / produktside: <https://www.analog.com/en/products/max6675.html>

---

# Compile-time valg

Valg af sensortype og OLED foretages i `main.c` med `#define`.

Aktuel konfiguration:

```c
#define max31855
//#define oled
```

Det betyder:

* MAX31855-driveren anvendes.
* OLED-displayet er ikke aktivt i den aktuelle build.

Hvis `max31855` fjernes eller udkommenteres, anvendes MAX6675-driveren i stedet.

Bemærk: I den viste `main.c` bør preprocessor-grenen i sensorloopet bruge `#else` i stedet for `#elif`:

```c
#ifdef max31855
    temperature[i] = max31855_readTemp(i);
#else
    temperature[i] = max6675_readTemp(i);
#endif
```

---

# Sensorforbindelser

Der anvendes fælles SPI-bus. Hver sensor har sin egen Chip Select.

| Sensor   | Chip Select |
| -------- | ----------- |
| Sensor 1 | CS1         |
| Sensor 2 | CS2         |
| Sensor 3 | CS3         |
| Sensor 4 | CS4         |

SPI-ben:

* SCK
* MISO

MAX6675 og MAX31855 kræver ikke MOSI.

---

# USB-kommunikation

Enheden optræder som en virtuel COM-port.

Data udsendes periodisk som JSON. Den aktuelle firmware sender to temperaturer:

```json
{"temp1":25.12,"temp2":623.50}
```

Transmission sker via:

```c
CDC_Transmit_FS(buffer, len);
```

Opdateringsperiode:

```c
HAL_Delay(300);
```

Det giver cirka 3 opdateringer pr. sekund, plus den ekstra læsetid for sensorerne.

---

# Temperatur-nøjagtighed

## IC-opløsning

Både MAX31855 og MAX6675 rapporterer termoelementtemperaturen med 0,25 °C opløsning. Det betyder, at USB-output med to decimaler kan vise værdier som `623.50`, men den reelle kvantisering er stadig 0,25 °C.

## IC-nøjagtighed

For selve interfacekredsen gælder typisk:

| Chip     | Opløsning | Angivet nøjagtighed, relevant område |
| -------- | --------- | ------------------------------------ |
| MAX31855 | 0,25 °C   | ±2 °C for K-type fra -200 °C til +700 °C |
| MAX6675  | 0,25 °C   | 8 LSB fra 0 °C til +700 °C ≈ ±2 °C |

## Praktisk systemnøjagtighed

Den samlede praktiske nøjagtighed er normalt dårligere end IC-specifikationen alene, fordi den også afhænger af:

* termoelementets tolerance, typisk flere °C ved høje temperaturer
* termisk kontakt mellem føler og målepunkt
* cold-junction temperatur ved printet
* temperaturgradienter omkring chip og skrueklemmer
* støj og jordforbindelse
* kalibrering

For målinger omkring 600 °C bør man derfor ikke forvente bedre end cirka ±2 °C fra konverteren alene. Med standard K-type termoelement og praktisk montage er en samlet fejl på cirka ±3 til ±6 °C realistisk uden kalibrering. Bedre nøjagtighed kræver referencekalibrering ved relevante temperaturpunkter.

---

# Temperaturmåling i firmware

Temperaturerne læses i hovedloopet:

```c
for (int i = 0; i < 2; i++) {
#ifdef max31855
    temperature[i] = max31855_readTemp(i);
#else
    temperature[i] = max6675_readTemp(i);
#endif
    HAL_Delay(1);
}
```

MAX31855 initialiseres med:

```c
max31855_init();
```

MAX6675 initialiseres med:

```c
max6675_init();
```

---

# OLED-display

OLED er valgfrit og er i den aktuelle `main.c` slået fra:

```c
//#define oled
```

Når OLED aktiveres, initialiseres displayet med:

```c
ssd1306_Init();
DisplayData();
```

---

# Software-flow

```text
Start
  │
  ├─ Initialisering
  │    ├─ GPIO
  │    ├─ SPI
  │    ├─ TIM2
  │    ├─ USB CDC
  │    └─ OLED, hvis aktiveret
  │
  ├─ Læs temperatur fra sensor 1 og sensor 2
  ├─ Formatér JSON
  ├─ Send JSON via USB
  └─ Vent 300 ms
       │
       └─ Gentag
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

## Kompilering

Build:

```text
Project → Build Project
```

Firmware genereres typisk som:

```text
Debug/TempLogger.elf
Debug/TempLogger.bin
```

---

# Kendte begrænsninger

* Den aktuelle firmware læser kun 2 sensorer, selvom GPIO er forberedt til 4 CS-linjer.
* OLED er slået fra i den aktuelle build.
* Relæstyring/hysterese er ikke aktiv i det viste hovedloop.
* MAX31855 fejlstatus rapporteres endnu ikke i USB JSON-output.
* Ingen fejlhåndtering ved USB-overløb eller `CDC_Transmit_FS()` busy-status.
* Ingen datalogning til intern flash eller SD-kort.

---

# Fremtidige forbedringer

* Aflæsning og JSON-output for alle 4 sensorer
* Rapportering af MAX31855-fejlstatus i JSON
* USB kommando-interface
* SCPI interface
* Konfigurerbare temperaturgrænser
* Kalibreringsfunktion
* PC GUI til overvågning

---

# SCPI

Kan tage udgangspunkt i:

<https://github.com/Jana-Marie/stm32g4xx_usb_cdc/tree/main>

Andre SCPI interfaces:

Arduino:

<https://github.com/Vrekrer/Vrekrer_scpi_parser>

---

# Licens

Projektet benytter STM32 HAL og STM32 USB Device Library fra STMicroelectronics.

Se de respektive licensfiler i ST-pakkerne for detaljer.
