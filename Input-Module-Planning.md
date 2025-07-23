# Tacent Input Module

The next module for Tacent is going to be for controller and gamepad input.

The Input Module handles retrieving input from various devices including gamepads that may be attached. A few definitions are helpful to describe the types and nomenclature used in this module. We'll start from the top-down.

## Controller
A controller is a hardware device attached to your computer that supports providing the computer with one or more forms of input. Usually the word controller is used in the context of gaming. An example controller is a 'gamepad'. We use gamepad to mean the canonical gaming input contoller with two joysticks, a d-pad, 4 face buttons, 2 triggers and 2 bumbers (essentially an XBoxOne controller). There is a one-to-one mapping between the specific tController sub-class and a physical device. The tController base class provides common functionality for a sub-classed tController type. Currently the only supported controller is a gamepad (XBoxOne controller, 8BitDo, etc). A possible additional controller would be a RacingWheel. All instances of a tController have a unique identifier in case multiple are plugged in simultaneously. Controllers contain one or more "components" described below.

## Component
A component is one of possibly many pieces of "independent" input hardware in a controller. For example, a gamepad controller has two joysticks, multiple buttons, triggers, and a d-pad. A component is basically a base class that contains a unique identifier/name for every part of a controller. Some components have multiple dependent parts. For example, a joystick has two axis units (and sometimes a push button), but these are driven by a single physical 'stick' which means that, for example, dead-zone calculations need to take into account _both_ axes to be done correctly.

## Unit
The atom of the input world. Indivisible. An input unit is one of (usually many) pieces of hardware in a controller that reads a _single_ user input. A physical button contact pad, for example, is an input unit. So is one of the axes of a joystick. Note that a joystick is not a unit -- it is a component made with two axis units, one for each orthogonal direction, and possibly a boolean unit if the joystick itself can be clicked down. There is a one-to-one mapping between the tUnit class and a physical electro-mechanical device that reads a _single_ value. Units do not do any input processing so no dead-zone or anti-jitter functionality exists in units themselves -- they simply get updated/clamped and have accessors. Units come in 2 flavours: continuous and discrete. Continuous are for things like a single joystick axis, a slider, trigger, etc. They report continuous values. Discrete have a limited and countable number of states and are implemented via an event queue. Things like buttons have only 2 descrete states (pressed or not) and an event drives the state (pressing or releasing). Buttons get pressed and released, switches get toggled, selectors get selected. The supported input units are described below.

## Architecture Overview
In short, a controller is made up of components, and components are made up of units.
* Controllers are uniquely identified and have names.
* Components are uniquely defined within a controller and have names.
* Units are uniquely defined within a component.
All three exist in the tInput namespace and have base classes: tController, tComponent, and tUnit.

Sub classes start with the following prefixes to identify them:
* tCont : Tacent Input Controller.
* tComp : Tacent Input Component.
* tUnit : Tacent Input Unit.

The input controller system (tControllerSystem) pulls all this together and is the workhorse of the system. It is described farther down.

## Supported Units

* tUnitDiscreteBool  
A binary unit that is either on or off. Think buttons and switches. No intermediate states. The tUnitDiscreteBool has a current state boolean member, a polling state boolean member, as well as an event queue of state changes which, when processed, will bring the current state 'up to date' with the polling (raw) state.

* tUnitDiscreteMulti  
An input unit with multiple input states. Things like a button that responds to (a discrete number of) different pressure levels, or a selector like on old TVs to choose the channel. The tUnitDiscreteMulti has a current state enum member, a polling state enum member, as well as an event queue of state changes which, when processed, will bring the current state 'up to date' with the polling (raw) state. Note that pressure-sensitive buttons aren't really a thing any more, so we'll stick with selectors.

* tUnitContinuousAxis  
An input unit that contains a value in [-1.0, 1.0]. Components like a joystick are made up of two of these.

* tUnitContinuousDisp  
An input unit that reports a value in [0.0, 1.0]. Displacement units may or may not return to any default/resting position if untouched. Components that use these may need anti-jitter and/or dead-zones to be implemented, but this depends on the particular component rather than tUnitContinuousDisp. Components that use a tUnitContinuousDisp include sliders, triggers (return), and dials.

* tUnitContinuousWind  
An input unit for things like wheels that may be turned more than a full rotation in either direction. Scrubbers and some volume controls may follow this pattern as well. The angle or displa3cement of these units is unbound: [-inf, inf]

## Supported Components

* tCompButton  
Contains a single tUnitDiscreteBool. Buttons always return to their default off state when not physically held down.

* tCompSelector  
Contains a single tUnitDiscreteMulti. Airplanes have this sort of selector component. Some coffee machines as well. And of course old TV channel selectors.

* tCompSwitch  
Contains a single tUnitDiscreteBool. Switches remain in the state they're set to last. On or off.

* tCompDirPad  
D-Pads are made of dependent tUnitDiscreteBool units, one for each or the 4 cardinal directions. They are dependent because they are mechanically restricted from all being pressed at the same time. Typically only one or two of the 4 direction buttons may be simultaneously engaged (at 45 degrees some support 2). They all return to the off state if no physical input.

* tCompTrigger  
Made up of a single tUnitContinuousDisp. Dead-zone implemented for values close to zero, plus optional anti-jitter. Returns to 0 if no physical input applied.

* tCompPedal  
Made up of a single tUnitContinuousDisp. Dead-zone implemented for values close to zero, plus optional anti-jitter. Returns to 0 if no physical input applied.

* tCompJoystick  
A joystick contains one tUnitContinuousAxis for the horizontal (X) direction, and another for the vertical (Y) direction. The axes of a joystick are NOT independent since the same physical stick displaces both X and Y magnets for the hall effect transistors to pick up. This class implements dead-zone and anti-jitter correctly as it can read both axes. It's 'resting' position is (0,0) and is unstable due to the small physical forces (often springs) keeping it there. No physical input and a joystick returns to (0,0) for both X and Y axes.

* tCompDial  
Made up of a single tUnitContinuousDisp. Dials do not return to 0. Implement anti-jitter but no dead-zone. Used for things like volume control knobs that have limited rotation range (say from 0 to 10).

* tCompSlider  
Made up of a single tUnitContinuousDisp. Sliders do not return to 0. Implement anti-jitter but no dead-zone.

* tCompWheel  
Made of a tUnitContinuousWind.

* tCompScrubber  
Made of a tUnitContinuousWind.


## Input System
The input controller system (tControllerSystem) is responsible for managing controllers. It allows the client to register callbacks when important things happen like the addition of a new controller or the removal of an existing one. A particular model of controller has specifications detailing how quickly it can sample user input. From what I can tell this sampling rate applies to all components of the controller at once. Querying the attached controllers by the input system is done on a separate 'polling' thread.

### Hardware Sampling Rate
Controllers vary quite a bit in terms of the hardware, and in particular the DACs, used for sampling the analog components like joystick deflections. An example of a not particularly fast controller sampling rate is 125Hz for the XBoxOne controller. An example of a fast controller polling rate is 1000Hz for the 8BitDo controllers. This number is quite important in terms of determining an appropriate polling frequency.

### Polling Thread
The polling thread runs at a high frequency -- user configureable but hundreds of Hz is not unreasonable. In this polling thread the controller hardware is read using system APIs. In particular xinput on Windows, and the fcntl/joystick APIs on Linux. The polling thread then updates the units for the controller in question. For units with 'discrete' in their name, the polling (raw) state is updated and an event is queued if the polling state has changed from the previous poll. This allows things like button presses and releases to 'not be missed' if they happen so quickly that they are within a single main thread update. Updates to the input units, including event queues, are protected by mutexes. The required polling thread frequency is described below.  

*NOTE* I'm moving to a separate polling thread per controller -- but don't feel like updating this Wiki page fully. A thread per controller has a number of benefits:
* It simplifies the code and makes it easy to enter the low frequency 'detect if a controller has been plugged in' mode. With a single polling thread we'd have to run it at the high polling frequency if ANY controller was plugged in... and keep track if elapsed times.
* It allows polling of different controllers at different frequencies.

### Main Thread
Main thread updates are typically slower -- in the order of 60Hz. The client of tControllerSystem is responsible for registering callbacks that it cares about (like controller connection/disconnection) on construction (which starts up the polling thread), calling an 'Update' function periodically (usually at the current framerate), and reading any values from the controllers it cares about. The destructor will automatically perform any required shutdown including stopping the polling thread. An example main thread update rate may be 60Hz if it's running at 60fps.  

Any connection/disconnection callbacks are called in the context of the main thead when the Update function is called. The update function performs the following operations:  
* Call and client callbacks that are registered for controller connection/disconnection.
* Process a single event on any units that have the word 'discrete' in them -- these units have event queues. It is important that only one is done at a time so the main thread update loop can respond to any changes. Over multiple frames it will 'catch up' to the polling state. This ensures the main thread has a chance to react to any 'twitchy' state changes that were quicker than 33 or 16 milliseconds in duration.
* Process any dead-zones for all tUnitContinuousAxis and tUnitContinuousDisp units.
* Process anti-jitter for all tUnitContinuousAxis and tUnitContinuousDisp units.
After the update call, the client is free to read any component of any controller it feels like directly. The read calls of all the components also use mutexes to ensure consistent data and no collisions with updates from the polling thread.

### Polling and Sample Rate Overview
The Nyquist theorem (and also Shannon's theorem -- they are really the same thing) applies here. To read an analog signal without missing any crossovers of the time-axis, you need a sampling/polling frequency of no less than double the analog signal frequency.

The overall picture is basically 3 layers:  
1) Hardware sampling rate. Varies a lot between different hardware.
2) Polling thread frequency.
3) Main update thread frequency.

So if the hardware sampling rate (1) is 1KHz, it can represent up to a 500Hz signal. I believe this means a polling rate (2) of double (1KHz) should be sufficient. If we can detect contoller models (TBD) the input system should allow setting an appropriate polling frequency automatically. The main update thread frequency (3) is of course a different animal. We can't just set it as it's out of our control and spends an awful lot of time doing world updates. Plus it may be synched with rendering thread swaps etc. In any case, because it's generally much slower (say 60Hz), there is no hope of representing the 500Hz input signal. It would also need to be at 1000Hz. This is the reason we have the event system for continuous input units. The idea is that over time the main update can catch up to any state changes that the polling thread detects. Again, this guarantees not missing inputs, but requires the possibility of more than one item being in the event queue.

### Dead-zone and Anti-jitter  
We _could_ do things like dead-zone/anti-jitter calculations in the polling thread at the higher frequency but since there are no 'state changes' to manage, the result would be the same. It therefore makes sense to do these in the main thread update call. The polling thread should be as fast and efficient as possible. The main thread update also cares about 'components' and the dependencies between the different units. In the joystick component, for example, the update call knows that the two tUnitContinuousAxis units are dependent on each other and can make the dead-zone a proper circle rather than a square. A square is what you'd get if the axes were treated independently. The polling thread also cares about 'components'. It is important that all the units of a component get updated 'atomically'. This keeps things like the two axes perfectly in sync with each other when the main thread update does its work.
