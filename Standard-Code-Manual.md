This Arduino code is specifically written for USB ride control panels. It is compatible with
Arduino Leonardo and Arduino Micro boards.
Background
An Arduino microcontroller is the brain inside each of my controllers. It's what controls
the lights and sends keyboard keypresses to the computer. Arduino products are
incredibly versatile, and they can be very useful in hundreds, if not thousands, of
electronics applications. Unfortunately, they don't come with any software built-in. They
need a program to tell them what to do. Arduino products are easier to program than
other microcontrollers, but they still require a basic programming skill set. It is possible
for beginners to write code, but it might require hours of watching YouTube tutorials,
searching through forums, and reading through tons of reference material. My code is
perfect solution. It was designed for use with roller coaster games, and it has been
perfected over several years.
How do the controllers interact with the computer?
After the code is loaded, the computer sees the Arduino Leonardo and Micro boards as
generic USB keyboards. When a button on the controller is pressed, the board sends a
key-press to the computer via a USB connection. This is perfect for programs like No
Limits 2. Just assign the dispatcher hotkeys in NL2's setup menu and you're ready to
go. If you want to use a controller with a program with fixed hotkeys, you can easily
change the key map numbers in the code yourself.
How do the lights work?
Arduino Leonardo and Micro boards have outputs that can power LEDs. Make sure to
use the proper resistors if the LEDs used are rated for less than 6 volts.
Since the controllers act like regular USB keyboards, the data only travels one way, so
the lights are controlled internally by the Ardunio. For example, when the dispatch
button is pressed, the light(s) goes off, along with the A,B,C lights, for a number of
seconds. Then, they turn back on. This is all done from inside the Arduino without and
information from the computer it is connected to.
The lighting states are as follows:
Dispatch Light(s)
Blinking when not e-stopped, key on, and all function buttons/switches are in their
default/off states
Off when e-stopped, any function operator is turned on, or when the key switch is
locked
Timed-Off after dispatch is activated
A,B,C Lights
Blinking when the function is in its off state

On Solid when the function is in its on state
Off when e-stopped or the key switch is locked
Timed-Off after dispatch is pressed
E-Stop Light
On Sold when e-stop is off
Blinking when e-stop is on
Power Light
On when key switch is unlocked
Off when key switch is locked
Reset Light
On when e-stopped and the estop button is in the default position
Off when key switch is locked
What kind inputs and outputs can I have?
The inputs and outputs have been designed to be flexible enough to suit a wide variety
of controller configurations. The dispatch and A,B,C function buttons are set up for
monetary buttons. The A,B,C switch inputs are set up for maintained switches. There
are two options for e-stop. You can use a switch (knob, push/pull, etc...) or a button that
toggles the e-stop. There is also an optional on/off key input to enable/disable the
controller. The e-stop switch and the key switch calibrate themselves when the
controller is plugged in. Whatever position they are in on power up is their default
position. The default for key is on, and the default for estop is off.
The code is designed to have the following inputs:
(each input can be configured for dual-button enabling [where two buttons have to be
pressed together] using a using a series circuit)
1 Dispatch
3 (A,B,C) momentary function push buttons
3 (A,B,C) two-way (on/off) function selector switches
1 E-Stop momentary push button
1 E-Stop switch
1 Lock/Unlock two-way (on/off) keyed or non-keyed selector switch
The code is designed to have the following outputs:
(each output can be wired to multiple lights/relays using a parallel circuit)
1 Dispatch light
3 Function button lights, one assigned for each function button
1 E-stop light
1 Power light
1 Reset light

See wiring diagrams for details.
[Standard Wiring Diagram.pdf](https://github.com/jackguycustomproducts/CoasterPanel/files/10798544/Standard.Wiring.Diagram.pdf)

You use this software and the associated diagrams at your own risk. By using this code, you acknowledge that you are 100% responsible for any and all damage to property or personal injuries. Do not use this product if you do not have a strong working knowledge of electronics. Do not misuse this code or diagrams.