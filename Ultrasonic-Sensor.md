Ultrasonic Sensor

## Hardware Circuit

## Python HAL Driver example

```python
import hal_usonic as usonic

def main():
    # Initialize Ultrasonic Sensor HAL driver 
    usonic.init()
     
    #Read distance from Ultrasonic sensor
    while(True):
        dist = usonic.get_distance()

        print("dist = " + str(dist))
```