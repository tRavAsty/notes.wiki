As introduced in its official [page](https://simpy.readthedocs.io/en/latest/), SimPy is a process-based discrete-event simulation framework based on standard Python.
What does continuous simulations mean? It says SymPy has no features that help user with continuous simulation with SimPy. But I do understand that SimPy is better in processes interact with each other or with shared resources.
### Concepts
``processes`` The behavior of active components, I could take it as node in network, but it could be the process running in the node either.

``environment`` Where all processes live, I could take it as whole network?

``Timeout`` A method of the Environment that allow a process to sleep for the given time.

``events`` Interaction between processes. SimPy provides functions like waiting for a process, and interrupting another process. 

Waiting for a process is like fork a child process and wait till it ends, like this:

```Python
>>> class Car(object):
...     def __init__(self, env):
...         self.env = env
...         # Start the run process everytime an instance is created.
...         self.action = env.process(self.run())
...
...     def run(self):
...         while True:
...             print('Start parking and charging at %d' % self.env.now)
...             charge_duration = 5
...             # We yield the process that process() returns
...             # to wait for it to finish
...             yield self.env.process(self.charge(charge_duration))
...
...             # The charge process has finished and
...             # we can start driving again.
...             print('Start driving at %d' % self.env.now)
...             trip_duration = 2
...             yield self.env.timeout(trip_duration)
...
...     def charge(self, duration):
...         yield self.env.timeout(duration)
```
Interrupting another process is like parent process kill or suspend a child process. User could call SimPy's ``interrupt()`` method like this:
```Python
>>> def driver(env, car):
...     yield env.timeout(3)
...     car.action.interrupt()
```

```Python
>>> env = simpy.Environment()
>>> car = Car(env)
>>> env.process(driver(env, car))
<Process(driver) object at 0x...>
>>> env.run(until=15)
Start parking and charging at 0
Was interrupted. Hope, the battery is full enough ...
Start driving at 3
Start parking and charging at 5
Start driving at 10
Start parking and charging at 12
```

### Schedule
When a process yields an event, the process gets suspended. SimPy resumes the process, when the event occurs (we say that the event is triggered). I think it looks like multi-process management.

### Shared Resources
Shared resource could be simulated as an object called ``simpy.Resource(env,capacity)`` in SimPy, it should be referenced in processes, using the same environment as process does. Example could be like this:

```Python
>>> import simpy
>>> env = simpy.Environment()
>>> bcs = simpy.Resource(env, capacity=2)
>>> for i in range(4):
...     env.process(car(env, 'Car %d' % i, bcs, i*2, 5))
<Process(car) object at 0x...>
<Process(car) object at 0x...>
<Process(car) object at 0x...>
<Process(car) object at 0x...>
>>> env.run()
Car 0 arriving at 0
Car 0 starting to charge at 0
Car 1 arriving at 2
Car 1 starting to charge at 2
Car 2 arriving at 4
Car 0 leaving the bcs at 5
Car 2 starting to charge at 5
Car 3 arriving at 6
Car 1 leaving the bcs at 7
Car 3 starting to charge at 7
Car 2 leaving the bcs at 10
Car 3 leaving the bcs at 12
```
I think SimPy website provides really good [examples](https://simpy.readthedocs.io/en/latest/examples/index.html), [reference](https://simpy.readthedocs.io/en/latest/api_reference/index.html) and [manual](https://simpy.readthedocs.io/en/latest/topical_guides/index.html). But I feel like SimPy more like a concurrency management tool rather than a good network simulator, since it has no good library of various network protocols. Let's focus on that p2p network module.
