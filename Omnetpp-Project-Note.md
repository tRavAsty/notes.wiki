## c++ file
```
WATCH(counter)
```
It makes it possible to see the counter value in the graphical runtime environment (LeftBottum GUI).
```
 counter = par("limit");
```
It makes C++ code to read the parameter in the _initialize()_, and assign it to the _counter_. You can assign parameters either in NED file or from _omnetpp.ini_.
```
if (msg-> isSelfMessage())
```
It will handle message if this is sent by itself.
```
scheduleAt(simTime()+1.0,event)
```
It will resend event message after a second.
```
bubble("message lost");
```
It will show a bubble dialog when simulation.


## ned file
```
exponential(1)
uniform(0,1)
truncnormal(3,1)
```
They are different random number that can be used both in ned file or ini file. Since they are deterministic functions, you need to set different seed if you want to get different result.
## ini file
Network is initialized here
if you want to build multiple network, you can set configuration as follows:
```
[General]
#nothing here
[Config Network1]
network = N1
[Config Network2]
network = N2
...
```
And after building whole network model, you can select File-->Set up a Configuration in simulation GUI to set up different configurations.
```
Tictoc4.t*c.limit=5

Tictoc4.*.limit=5

**.limit=5
```
They have the same effect since _omnetpp.ini_ supports wildcards. The difference between * and ** is that * will not match a dot and ** will. 
