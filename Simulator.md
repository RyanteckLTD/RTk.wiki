USING THE CONSOLE SIMULATOR
----

If you don't have a ProMicro or any other Arduino, or if perhaps you
want to use this library to help you simulate GPIO on a Mac/PC/Linux
machine for later running on a Raspberry Pi, here is how you can
do that.

I will explain a full worked example using the sample test code.

Edit the testLED.py and change the arduino line so it says this:

    import anyio.console.GPIO as GPIO
    LED = 15

This imports a 'simulated' GPIO that runs inside the console window
of the python program when you run it.

Now run the code like this (python2 only at the moment!):


    python testLED.py


You will get this output:


    PIN   0123 4567 89AB CDEF G
    MODE  XXXX XXXX XXXX XXXO X
    STATE XXXX XXXX XXXX XXX0 X

    PIN   0123 4567 89AB CDEF G
    MODE  XXXX XXXX XXXX XXXO X
    STATE XXXX XXXX XXXX XXX1 X

    PIN   0123 4567 89AB CDEF G
    MODE  XXXX XXXX XXXX XXXO X
    STATE XXXX XXXX XXXX XXX0 X

    PIN   0123 4567 89AB CDEF G
    MODE  XXXX XXXX XXXX XXXO X
    STATE XXXX XXXX XXXX XXX1 X


You can see column 'F' (GPIO 15) is set as MODE output, and it's STATE
changes from 0 to 1 - this is your simulated LED flashing!!


Now to test a GPIO input.

Modify the testButton.py so that the arduino line looks like this:


    # Arduino
    import anyio.console.GPIO as GPIO
    BUTTON = 4


Run it like this (python2 only at moment!):

    python testButton.py


You will see this on the screen:

    released
    released
    released
    released
    released
    released


The GPIO 4 for the button is currently high, so this is detected as the testButton.py
as a released button.

Now on the console (while it is scrolling) type 40 then press ENTER.

The first character is the PIN identifier (0-9 A-F) and the second character
is a command (0=setlow, 1=sethigh, I=makeinput, O=makeoutput)

Now you should see this:


    4released
    released
    released
    0released
    released
    
    pressed
    pressed
    pressed
    pressed
    pressed


You have just pressed the button! (GPIO 4 is now zero/low so the testButton.py
program sees this as a pressed button).

To release the button, type 41 ENTER into the console to set the input pin high.

It's not pretty, but it does work, and it's good enough sometimes for me to
write new code on the train when I don't have a Raspberry Pi to hand. When I get
home I load the code onto my Raspberry Pi, modify the 'import' back to RPi.GPIO
and the code usually works first time!