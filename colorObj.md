## colorObj

## Abstract:

We're human, we love colors. All sorts of hardware deal with color. Wouldn't it be nice to have a common object that can contain and manipulate colors? Take a color from one piece of hardware and pass it to another? Take a starting point of a color and blend other colors into it to create new colors? This is what colorObj is all about. Describing and manipulating colors to use with different hardware. 


### Constructors.

`
colorObj(RGBpack* buff)
`

If you look at the memory required to hold a color object, it typically runs at about 8 bytes. This is fine until you was a bunch of them, like in a bitmap. Suddenly you really want this information packed as tightly as possible. RGBpack packs this down to 3 bytes per color (Or pixel). Less than half the memory footprint. This constructor is for creating a color object from a RGBpack color.

`
colorObj(byte inRed, byte inGreen, byte inBlue)
`

Your standard "build a color from primary red green and blue values". The primary values are 0..255 or one byte each.

`
//colorObj(colorObj* inColor)
`

This one I was never able to get to work. Its a copy constructor taking a pointer to a colorObj and using that to create a new instance of itself. The problem was that the compiler kept getting this mixed up with the next constructor that takes a word as input.

`
colorObj(word color16)
`

color16 is a special way to describe a color in 16 bits (2 bytes). You do loose some color information with this compression, but its used by a large variety of displays. So its very important to have in our bag of tricks. This is why it was kept instead of the copy constructor above.

`
colorObj(void)
`

This is the "I don't care what color, just allocate some room" constructor. Very handy for grabbing a "blank" color to use as a receptacle for building a color. 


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