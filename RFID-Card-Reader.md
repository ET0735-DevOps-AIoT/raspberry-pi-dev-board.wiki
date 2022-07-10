# RFID Card Reader

The RFID RC522 module is connected to the Raspberry Pi via SPI.

## Hardware Circuit

## Python HAL Driver examples

### Initialization for RFID Card Reder
TBD

```python
from hal import hal_rfid_reader

```



```python
def main():

   reader = rfid_reader.init()

   while True:
        id = reader.read_id_no_block()
        id = str(id)

        print("RFID card ID = " + id)

```