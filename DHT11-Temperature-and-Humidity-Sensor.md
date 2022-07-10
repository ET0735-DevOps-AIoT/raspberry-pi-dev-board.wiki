## Hardware Circuit

## Python HAL Driver example

```python
from hal import hal_temp_humidity_sensor as temp_humid_sensor

def main():
    # Initialize DHT 11 Temperature and Humidity HAL driver 
    temp_humid_sensor.init()

    while(True):
        value_list = temp_humid_sensor.read_temp_humidity();

        print("Temperature = " + str(value_list[0]))
        print("Humidity = " + str(value_list[1]))

        #Delay for 2 seconds before reading from DHT11 sensor to allow time for sensor readings to stabillise
        time.sleep(2)
```