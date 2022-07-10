## Hardware Circuit

## Python HAL Driver example

```python
import hal_ir_sensor as ir_sensor

def main():
    # Initialize LED HAL driver 
    hal_ir_sensor.init()

    #Read from IR Sensor
    while(True):
        value = ir_sensor.get_ir_sensor_state()
        print("IR Sensor = " + str(value))
```