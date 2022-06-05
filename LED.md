# LED demo

## Hardware Circuit

## Python HAL Driver example

```python
import hal_led as led

def main():
    # Initialize LED HAL driver 
    led.init()

    #Set LED output level, 1 = ON, 0 = OFF
    led.set_output(1, 0)
```