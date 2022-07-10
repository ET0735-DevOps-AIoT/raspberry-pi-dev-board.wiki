## Hardware Circuit

## Python HAL Driver example

```python
from hal import hal_temp_humidity_sensor as temp_humid_sensor

def main():
    # Initialize DHT 11 Temperature and Humidity HAL driver 
    servo.init()

    pos = 0

    # Set servo to 0 degrees position
    servo.set_servo_position(pos)

    while(True):
        #Rotate servo to "pos" degress
        servo.set_servo_position(pos)
        
        #Increment servo position by 10 degrees
        pos = pos + 10

        #Move servo back to 0 degree position when servo reaches 180 degrees position
        if pos == 180:
            pos = 0
```