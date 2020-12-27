During the summer I always, always, have the fan running by my side. So eventually, it got pretty tedious to have to turn it on and off every time I got into or out of my room. And this process gets even worse in the middle of the night, while in bed. Something had to be done... so I decided to add a remote.

<img src="https://github.com/nlamprian/fanIR/wiki/assets/switch.jpg" width="600" alt="switch" />

My first objective was that the whole build would be completely removable, with as little effort as possible, and that the fan would operate without it as normal. So that left me with having to actuate the main switch in order to control the fan. For that purpose, I used a servo.

<img src="https://github.com/nlamprian/fanIR/wiki/assets/adapter.jpg" width="600" alt="adapter" />

I pulled the knob from the switch, and the shaft was revealed. Then I needed to create a coupler between the servo and the shaft. For that I used [LocTite Ultra Repair](http://www.loctite-consumer.co.uk/en/products/ultra-repair/ultra-repair-box.html). This is basically a putty that you knead, and after a couple of minutes, it solidifies and becomes quite strong. I took a piece of the putty, put it on one of the servo's horns, gave it a rough shape, pressed against the shaft, waited for a minute, and then I wobbled it a little bit to make sure that later I would be able to pull it out. After 3 minutes, I took it, did some dremeling on it, and then it was ready.

<img src="https://github.com/nlamprian/fanIR/wiki/assets/power.jpg" width="600" alt="power" />

Next I needed to bring power inside the project's enclosure. For that, I took the AC from the fan's panel and used it to power a power supply that would provide me with the necessary 5VDC.

Something that needs to be considered is that the mounting of the servo is not going to be perfect. That means that there will always be some arbitrary force on the servo. And this creates 2 issues:
* It's not going to be enough to say rotate by some specific angle to change the fan's speed. Depending on the position of the switch, we'll need to rotate by such an angle that will generate the necessary torque for the switch to transition to the next position. Keep that in mind for later, when we'll try to write the code.
* Due to that arbitrary force, the servo will constantly be trying to go to its requested angle, and thus will always be consuming power. For this, I picked a MOSFET so I can cut the power to the servo, when the servo is sitting.

The MOSFET I used is a STP16NF06 which is an overkill. We only need to sink at worst a couple hundred milliamps... so find a more appropriate one. I connected the gate of the FET to the Arduino with a 100Ohm resistor. I also added a pull-down resistor to the gate to make sure that the FET stays off when not used. Normally we'd use a 100KOhm resistor, but in this case I picked a 270KOhm resistor. During the noisy (due to the forces mentioned above) operation of the servo, some fluctuations are introduced on the main power line that can end up preventing the FET from turning fully on. I didn't bother getting into it. I just found out that the 270KOhm value doesn't make the voltage divider to fall below 4V, and I moved on.

For the remote operation I used [this](https://www.sparkfun.com/products/10266) IR receiver, and [this](https://www.sparkfun.com/products/11759) IR remote. You don't need to know anything about IR communication. You just need to know that there is [this](https://github.com/pAIgn10/IRRemoteControl) library that simplifies things. While assembling, pay attention to which the 5V and GND pins of the receiver are... I mixed them, and I burned a receiver.

<img src="https://github.com/nlamprian/fanIR/wiki/assets/schematic.png" width="600" alt="schematic" />

Take a perfboard, solder everything together, and the hardware is ready.

<img src="https://github.com/nlamprian/fanIR/wiki/assets/board.jpg" width="600" alt="board" />

I used springs to secure the enclosure on the fan. There weren't any issues with vibrations and noise. Drill any necessary holes, and then put everything inside the box. Don't forget to drill a hole on top of the enclosure to take the receiver out in the open.

<img src="https://github.com/nlamprian/fanIR/wiki/assets/fsm.png" width="650" alt="fsm" />

As mentioned above, we need to know at what position the switch is in order to provide the right angle to the servo for the switch to transition. For that we need a finite state machine (if you don't know what a state machine is, Mathworks has some very nice [videos](http://www.mathworks.com/videos/understanding-state-machines-what-are-they-1-of-4-90488.html) on the topic that can help you understand.) Whenever we press a button on the remote, and we cause a state transition (speed change) and a side-effect (the servo rotation).

Having defined the state machine, from there on things are pretty simple. All we have to do is implement the state machine (`transition` function) and the servo interface (`setSpeed` function).

<img src="https://github.com/nlamprian/fanIR/wiki/assets/enclosure.jpg" width="600" alt="enclosure" />

You can see how the system performs, [here](https://www.youtube.com/watch?v=_2cOVIHtIOk). You can clone the [project](https://codebender.cc/sketch:49068) directly at codebender.

That's all. I hope you find this project useful.