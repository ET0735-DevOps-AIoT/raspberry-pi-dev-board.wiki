## Hardware Circuit

## Python HAL Driver example

```python
import hal_buzzer as buzzer

def main():
    # Initialize Buzzer HAL driver 
    buzzer.init()

    #Beep the buzzer for 500ms
    buzzer.short_beep(0.5)
```