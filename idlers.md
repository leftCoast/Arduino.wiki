## idlers 

## Abstract:  
Many times when coding you want something to "Just run by itself". Have an LED blink without having to deal with it, keep a buffer full from a file, run an animation, things of that nature. This is where idlers come into play. Classes that derive from idler have the ability to run in the "background". At least enough like running in the background that it frees the program writer up for thinking about other things. And that's really all that needs to be accomplished.

When a class inherits form idler, it gets a virtual idle() method that it can fill out with what it want's to do during "idle time". Its like getting it's own little piece of the main loop() thread to use for itself.

There are a couple of caveats to using idlers. First is to add idle(); as the first call on  your main loop() method. This is the call that allows all the idlers to function. The second? The second is to avoid using delay() like the plague! If you call delay() anywhere, you stop EVERYTHING in the entire program! Don't use it.

Actually, if you go further along into these libraries, you will run across litlOS & panels. This is set of classes that implement a multi sketch-swapping with touch screen OS. litlOS is used for coding handheld devices. This setup has a sleep() method you can call in your main loop()s that act like delay() leaving everything else running. Just thought I'd toss that in to give you a little hope for the future.


### Constructors.  

idler(void);