# CDC_doc.md

# USB CDC til SCPI Dataflow

Dette dokument beskriver, hvordan data bevæger sig gennem systemet fra en PC over USB CDC til SCPI-parseren og tilbage igen.

---

# Oversigt

Systemet anvender:

* STM32 USB CDC Device
* libscpi parser
* STM32Cube HAL
* USB Virtual COM Port

Dataflow:

```text
+----------------+
| PC Terminal    |
| Python Script  |
| VISA Client    |
+--------+-------+
         |
         | USB CDC
         v
+----------------+
| USB Stack      |
| usbd_cdc_if.c  |
+--------+-------+
         |
         | CDC_Receive_FS()
         v
+----------------+
| Receive Buffer |
| UserRxBufferFS |
+--------+-------+
         |
         | Flag:
         | is_new_data_ready
         v
+----------------+
| main() loop    |
+--------+-------+
         |
         | SCPI_Input()
         v
+----------------+
| libscpi Parser |
+--------+-------+
         |
         | Command Match
         v
+----------------+
| Callback       |
| Functions      |
+--------+-------+
         |
         | SCPI_Result...
         v
+----------------+
| SCPI_Write()   |
+--------+-------+
         |
         | CDC_Transmit_FS()
         v
+----------------+
| USB CDC IN     |
+--------+-------+
         |
         v
+----------------+
| PC Terminal    |
+----------------+
```

---

# Initialisering

USB CDC og SCPI initialiseres under opstart.

```c
MX_USB_PCD_Init();
MX_USB_Device_Init();

SCPI_Init(&scpi_context,
          scpi_commands,
          &scpi_interface,
          scpi_units_def,
          SCPI_IDN1,
          SCPI_IDN2,
          SCPI_IDN3,
          SCPI_IDN4,
          SCPI_InputBuffer,
          SCPI_INPUT_BUFFER_LENGTH,
          SCPI_ErrorQueueData,
          SCPI_ERROR_QUEUE_SIZE);
```

Efter initialisering afventer systemet indkommende USB-data.

---

# Modtagelse af CDC Data

Når PC'en sender data over USB CDC, kaldes:

```c
CDC_Receive_FS()
```

Typisk implementering:

```c
static int8_t CDC_Receive_FS(uint8_t *Buf, uint32_t *Len)
{
    is_new_data_ready = 1;
    new_data_length = *Len;

    memcpy(Buf, UserRxBufferFS, *Len);

    USBD_CDC_ReceivePacket(&hUsbDeviceFS);

    return USBD_OK;
}
```

---

# Hvad sker der i CDC_Receive_FS()

Funktionen udfører:

1. Registrerer at nye data er modtaget

```c
is_new_data_ready = 1;
```

2. Gemmer antal bytes

```c
new_data_length = *Len;
```

3. Genaktiverer USB endpoint

```c
USBD_CDC_ReceivePacket(&hUsbDeviceFS);
```

Så USB kan modtage næste pakke.

---

# Hovedloop

Hovedprogrammet overvåger et flag.

```c
while (1)
{
    if (is_new_data_ready)
    {
        SCPI_Input(
            &scpi_context,
            UserRxBufferFS,
            new_data_length);

        is_new_data_ready = 0;
    }
}
```

Dette er forbindelsen mellem USB CDC og SCPI.

---

# Overgang fra CDC til SCPI

Den centrale linje er:

```c
SCPI_Input(
    &scpi_context,
    UserRxBufferFS,
    new_data_length);
```

Her afleveres:

* Pointer til SCPI context
* Modtaget CDC buffer
* Antal modtagne bytes

til libscpi parseren.

Eksempel:

PC sender:

```text
*IDN?
```

CDC modtager:

```text
0x2A 0x49 0x44 0x4E 0x3F
```

Disse bytes sendes direkte til:

```c
SCPI_Input(...)
```

---

# SCPI Parser

Parseren analyserer kommandoen.

Kommandoer defineres i:

```c
scpi_commands[]
```

Eksempel:

```c
const scpi_command_t scpi_commands[] =
{
    {
        .pattern = "*IDN?",
        .callback = SCPI_CoreIdnQ
    },

    {
        .pattern = "MEASure:VOLTage:DC:INput?",
        .callback = EXAMPLE_MeasureVoltageIn
    },

    SCPI_CMD_LIST_END
};
```

---

# Kommandomatch

Når parseren modtager:

```text
*IDN?
```

søges i kommandotabellen.

Match:

```c
.pattern = "*IDN?"
```

Callback udføres:

```c
SCPI_CoreIdnQ()
```

---

# Callback Funktion

Eksempel:

```c
scpi_result_t EXAMPLE_MeasureVoltageIn(scpi_t *context)
{
    SCPI_ResultDouble(context, 12.345);

    return SCPI_RES_OK;
}
```

Resultatet sendes tilbage til SCPI-biblioteket.

---

# SCPI Resultat

SCPI biblioteket formatterer svaret:

```text
12.345
```

og kalder:

```c
SCPI_Write()
```

via:

```c
scpi_interface.write
```

---

# SCPI Interface

```c
scpi_interface_t scpi_interface =
{
    .error   = SCPI_Error,
    .write   = SCPI_Write,
    .control = SCPI_Control,
    .flush   = SCPI_Flush,
    .reset   = SCPI_Reset,
};
```

---

# SCPI_Write()

Implementering:

```c
size_t SCPI_Write(
    scpi_t *context,
    const char *data,
    size_t len)
{
    while (CDC_Transmit_FS(
            (uint8_t*)data,
            len));

    return SCPI_RES_OK;
}
```

Funktionen sender data tilbage over USB CDC.

---

# CDC Transmission

Dataflow:

```text
SCPI_ResultDouble()
        |
        v
SCPI_Write()
        |
        v
CDC_Transmit_FS()
        |
        v
USB Endpoint IN
        |
        v
PC
```

---

# Eksempel: *IDN?

## PC sender

```text
*IDN?
```

---

## USB CDC

```c
CDC_Receive_FS()
```

sætter:

```c
is_new_data_ready = 1;
new_data_length = 5;
```

---

## Main Loop

```c
SCPI_Input(
    &scpi_context,
    UserRxBufferFS,
    5);
```

---

## Parser

Finder:

```c
.pattern = "*IDN?"
```

---

## Callback

```c
SCPI_CoreIdnQ()
```

genererer:

```text
STM,STM32G4,123456,1.0
```

---

## Output

```c
SCPI_Write()
```

↓

```c
CDC_Transmit_FS()
```

↓

USB CDC

↓

PC

---

# Vigtige Variable

| Variabel          | Beskrivelse          |
| ----------------- | -------------------- |
| UserRxBufferFS    | CDC modtagebuffer    |
| UserTxBufferFS    | CDC sendebuffer      |
| is_new_data_ready | Nyt dataflag         |
| new_data_length   | Antal modtagne bytes |
| scpi_context      | SCPI parser context  |
| scpi_commands     | Kommando tabel       |

---

# Kritisk Observation

I repositoryet findes følgende linje:

```c
memcpy(Buf, UserRxBufferFS, *Len);
```

Denne virker mistænkelig.

I STM32 CDC eksempler peger:

```c
Buf
```

typisk allerede på:

```c
UserRxBufferFS
```

Kopieringen giver derfor normalt ingen funktionel effekt.

Det egentlige dataflow er:

```text
CDC_Receive_FS()
      |
      v
is_new_data_ready = 1
      |
      v
main()
      |
      v
SCPI_Input()
```

og ikke selve memcpy-kaldet.

---

# Sammenfatning

Den afgørende overgang fra USB CDC til SCPI sker her:

```c
SCPI_Input(
    &scpi_context,
    UserRxBufferFS,
    new_data_length);
```

Dette er grænsefladen mellem:

```text
USB CDC Layer
```

og

```text
SCPI Command Parser
```

Alle SCPI-kommandoer passerer gennem denne funktion før de behandles af callbacks og returneres via:

```c
CDC_Transmit_FS()
```
