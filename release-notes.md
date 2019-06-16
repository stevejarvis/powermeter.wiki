Release Notes
=============
Created Sunday 27 January 2019

0.0.1
-----
It works! Hooked up with zip ties and the readings on the Wahoo Elemnt Bolt are reasonable. The major downside is it seems inconsistent. I'll hold a constant effort and most readings make sense, but mabe 1-2 out of 4 "3 second power" readings on the computer drop way down. Need to understand that better and figure out how to smooth it out.

And power use. Here's a couple places I think can be improved with the current hardware:

* gyro
	* Interrupt use on the gyro instead of holding a line high
	* Put the gyro to sleep when not asking for readings
		* See the datasheet, section 4.30 and 4.31, something to dial in once we get the rate of updates I think. Not seeing the rate of update provided in the library, though..
* load cell amp
	* [Put the load cell to sleep](https://github.com/bogde/HX711/blob/master/examples/HX711SerialBegin/HX711SerialBegin.ino#L56) when not asking for readings
		* This one I can trivially do for 1.0, still making note of it because... how many times am I waking it up per second? Is it actually better or is the startup process taking more power than if it just stayed "awake"?
			* Answer: Going to sleep and wake takes the better part of a second. Not doing that right now. Maybe doable depending on the update frequency.

![image2](uploads/9f2d7ff5ddfeaac74e17abfb8852f9e6/image2.jpeg)
![image4](uploads/aa0da0ab231100556d62fd03baaac797/image4.jpeg)
![image3](uploads/96c49fe4eff1929fa3b2cffdfaae3574/image3.jpeg)

0.0.2
-----
Focused on smoothing the data. Did this by increasing the sample rate to poll footspeed and force regularly, but only chunk them in averages and publish a power calculation every ~1 second. Force is still spikey, but I don't think it's wrong. 

![powers](uploads/ef5dc52090c877a96f32d69baea8919a/powers.png)