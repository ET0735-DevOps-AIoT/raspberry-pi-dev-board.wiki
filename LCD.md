# LCD

This is a short Wiki on how to use the LCD on the Raspberry Pi Development Board

## Hardware Circuit

## Python HAL Driver examples

### Initialization, Clear LCD screen and Displaying Text on LCD screen

```python
import hal_lcd as LCD

def main():
    # Create a new instance of LCD class and Initialize LCDHAL driver 
    lcd = LCD.lcd()

    # Clear the LCD screen
    lcd.lcd_clear()

    # Display the string "Hello" on LCD screen line 1
    lcd.lcd_display_string("Hello", 1)
```