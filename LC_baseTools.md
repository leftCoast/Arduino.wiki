# LC_baseTools

What do we have in here today?

[blinker](https://github.com/leftCoast/Arduino/wiki/blinker) - Originally a quickie for auto-blinking an LED without delay. This has been subsequently used in a bunch of different non-LED applications that wanted a timed boolean.

[colorObj](https://github.com/leftCoast/Arduino/wiki/colorObj) - Insanely handy and used EVERYWHERE in the library for passing around and manipulating colors.

[debug](https://github.com/leftCoast/Arduino/wiki/debug) - Basically just an easy way to add Serial.print() trace lines to code. Also can stop the code.

[idlers](https://github.com/leftCoast/Arduino/wiki/idlers) - Foundation for all background processing and used heavily.

[lists](https://github.com/leftCoast/Arduino/wiki/lists) - Dynamic linked lists. Most everything in the library uses these.

[mapper](https://github.com/leftCoast/Arduino/wiki/mapper) - Liner mapping functions. Set A goes from a-Start..a-End maps to set B b-Start..b-End. This is all done in floats.

mechButton - Button code with debounce. Developed for the doorbell. (not ready for prime time)

multiMap - Non-liner mapping functions. Set A goes from a-0..a-n maps to set B B-Start..B-End. This is also all done in floats.

PulseOut - Somewhat sloppy pulse out on any pin not using interrupts. Can be set to block while pulse is on (For servos).

resizeBuff - Easy way to manage dynamic memory. Not fully incorporated in the library, but getting there in a hurry.

runningAvg - Data smoother. Drop in a data value and it outputs the average of the last n data values entered.

timeObj - A kitchen timer. Set it for a timespan and start it. Then you can poll it to find when the time runs out. It takes care of rollover and is used everywhere in the library.