# LED demo

## Hardware Circuit

## Python HAL Driver example

```python
import hal_led as led
    # Initialize LED HAL driver 
    led.init()

    #Set LED output level, 1 = ON, 0 = OFF
    led.set_output(1, 0)
```