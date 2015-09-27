This project will give your Samsung Navibot vacuum cleaner a second life. You should have noticed that the robot can be scheduled at fixed hour, every day, but the mode used in that case is the normal cleaning mode. It's impossible to schedule a max cleaning mode, or even an edge cleaning mode.

In view of the above, I decided to make a little electronic circuit to make advanced scheduling, using a simple IR Led to control the robot, like the remote control does. 

Let's see what this circuit looks like :
<p align="center">
<a href="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/circuit-top.jpg" target="_blank"><img style="float: right;" src="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/circuit-top.jpg" width="250"></a>
<a href="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/circuit-bottom.jpg" target="_blank"><img style="float: right;" src="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/circuit-bottom.jpg" width="250"></a>
</p>

You could see that there's not so many components, moreover, all of them are not very expensive.
The biggest board on the photos is simply a prototyping board. I didn't take the time to make a real electronic circuit.

The board on the left is a teensyduino (arduino like). It is the brain of the device and it is a ready-to-use component that can be bought. It can be plugged to a computer (throught USB) to be programmed. The embedded program will activate the IR LED (on top of the photo) when you want the robot starts to clean.

The board on the right is a real-time clock, so the main board can be aware of the time and check regularly if a start command should be sent through the IR LED.

Below the components, just a few welds.

And this is how the software let you schedule clean startup. You can choose which sort of cleaning to start for every day of week and every hour from 0am to 12pm :

<p align="center">
<a href="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/scheduling.png" target="_blank"><img src="https://raw.githubusercontent.com/wiki/VirtualGit/NavibotArduino/images/scheduling.png"></a>
</p>

Now, you can check which [[main boards the provided software is compliant with|Supported-boards]], or if you want, you can [[learn more about the electronic circuit|Make-your-own]].