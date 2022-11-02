# Keypad

The Keypad is connected to the Raspberry Pi using a key matrix circuit of 3 columns and 4 rows and interfaced using the GPIO Python library.

## Hardware Circuit

## Python HAL Driver examples

### Initialization and Callback Function for Keypad driver
The HAL keypad driver uses a callback mechanism to notify the application when a key has been pressed.

```python
from threading import Thread
import hal import hal_keypad as keypad

#Empty list to store sequence of keypad presses 
password = []

#Call back function invoked when any key on keypad is pressed
def key_pressed(key):
    password.append(key)

    print(password)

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