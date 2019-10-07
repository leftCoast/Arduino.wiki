## colorObj

## Abstract:

We're human, we love colors. All sorts of hardware deal with color. Wouldn't it be nice to have a common object that can contain and manipulate colors? Take a color from one piece of hardware and pass it to another? Take a starting point of a color and blend other colors into it to create new colors? This is what colorObj is all about. Describing and manipulating colors to use with different hardware. 


### Constructors.

`
colorObj(RGBpack* buff)
colorObj(byte inRed, byte inGreen, byte inBlue);
//colorObj(colorObj* inColor);
colorObj(word color16);
colorObj(void);
`




### Other methods..

`
void setInverse(bool inInverse)
`

This call sets either using power or ground to switch on the LED. Typically this is set in the constructor and the user doesn't ever need to call this implicitly.

`
void setLight(bool onOff)
`

Turn the LED on or off. Again, this is used by the object and not typically called by the user. Its there if you want it. Or, if someone wants to override it and do something else.

`
void setBlink(bool onOff)
`

Starts or stops the blinker. Used quite frequently by the user for turning the blinking on and off.

`
bool	blinking();
`

Returns the running state of the blinker. Is it running or not?


`
void setTimes(float inOnMs, float inPeriodMs)
`

Used for changing the times of the blinker. Slower, faster, longer shorter. Very handy for dynamic blinking.

`
void	idle(void)
`

Because blinker inherits idler, it has an idle method. This is where everything happens in the background.
