## Hardware Circuit

## Python HAL Driver example

```python
from hal import hal_temp_humidity_sensor as temp_humid_sensor

def main():
    # Initialize DHT 11 Temperature and Humidity HAL driver 
    dc_motor.init()
    
    # Set motor speed to 100% PWM
    dc_motor.set_motor_speed(100)
    
    # Delay for 3 seconds
    time.sleep(3)

    # Set motor speed to 0% PWM to Stop motor
    dc_motor.set_motor_speed(0)


```