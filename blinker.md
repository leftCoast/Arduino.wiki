## blinker

## Abstract:

There are so many times, when working with code, you want something to blink an LED. Its the "hello world" of micro processor work. But there's more to it isn't there? A blinking LED shouldn't consume the entire useful output of your processor. It would be nice to just have it go off and do its blink thing, in the background, without getting in the way. This is what blinker was designed for. Hook an LED to a pin and ground, with the appropriate resistor, tell blinker what pin its using, and let it go. The LED blinks. It's magic!

Well actually, there is one caveat. You have to include a call to idle(); in your loop() method. idle() is what allows things that "run in the background" to run in the background. More on that later.

## Calls and usage:

Lets have a look at blink's constructor.

`
blinker(int inPin=defPin,float inOnMs=defOnMs, float inPeriodMs=defPeriodMs,bool inInverse=false);
`

Everything that can be passed in has defaults. Meaning you can just call this without any parameters and it'll just work. Actually it will blink pin 13, the usual pin number that Arduinos have their built in LED attached to .