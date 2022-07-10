# Keypad

The Keypad is connected to the Raspberry Pi using a key matrix circuit of 3 columns and 4 rows and interfaced using the GPIO Python library.

## Hardware Circuit

## Python HAL Driver examples

### Initialization and Callback Function for Keypad driver
The HAL keypad driver uses a callback mechanism to notify the application when a key has been pressed.

```python
import hal_keypad as keypad

#Call back function invoked when any key on keypad is pressed
def key_pressed(key):
    global lcd

    password.append(key)

    print(password)

    lcd.lcd_display_string(str(key), 2);
```

In the calling main function, a new Python Thread can be used to run the keypad scanning 

```python
def main():
    #Initialize the HAL keypad driver
    keypad.init(key_pressed)
    
    #Start the keypad scanning which will run forever in an infinite while(True) loop in a new Thread "keypad_thread"
    keypad_thread =  Thread(target=keypad.get_key)
    keypad_thread.start()

```