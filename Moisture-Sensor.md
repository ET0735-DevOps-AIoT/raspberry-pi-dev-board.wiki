## Hardware Circuit

## Python HAL Driver example

```python
import hal_moisture_sensor as moisture_sensor

def main():
    # Initialize Moisture Sensor HAL driver 
    moisture_sensor.init()

    while(True):
        value = moisture_sensor.read_sensor()
        print("Moisture Sensor = " + str(moisture_sensor.read_sensor()))
```