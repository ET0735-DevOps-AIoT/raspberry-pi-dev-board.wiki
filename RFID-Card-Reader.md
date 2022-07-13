# RFID Card Reader

The RFID RC522 module is connected to the Raspberry Pi via SPI.

## Hardware Circuit

## Python HAL Driver examples

### Initialization for RFID Card Reder
Import the hal_rfid_reader library for the RFID RC522 module

```python
from hal import hal_rfid_reader as rfid_reader

```



```python
def main():

   reader = rfid_reader.init()

   while True:
        id = rfid_reader.read_id_no_block()
        id = str(id)

        print("RFID card ID = " + id)

```