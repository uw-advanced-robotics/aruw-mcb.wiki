Before reading this, you should get familiar with the command/subsystem framework. See ARUW-EDU's
[tank drive curriculum](https://gitlab.com/aruw/controls/aruw-edu/-/wikis/MCB-Exercises/Curriculum-Tank-Drive#code-architecture)
for a simple overview of this portion of the codebase.

[[_TOC_]]

## Overview

The concept of a centralized list of usable "drivers" stems from the clutter that comes from
decentralized object instances. It is somewhat common in C++ embedded systems to store global
singletons in individual classes. A PWM controller, for example, may have a `getInstance()`
function that other members use to interface with the singleton controller. This becomes cluttered
and overwhelming when many singletons are introduced and when attempting to integrate these
singletons into a unit test environment.

The main drivers class present in this codebase is a container which stores static, global
instances of common hardware and architecture interfaces. Members of this class are intended to be
singletons, meaning only one instance of each exists in the system; furthermore, the expectation
is that they are instantiated (statically!) once when the system starts and remain until we shut
down. All interfaces in this class are used to interact directly with single hardware or
architecture components.

## How the codebase is set up to interface with the drivers class

Below is a partial diagram of the current drivers architecture. This diagram includes the majority
of the motor and scheduling pieces. This also includes the chassis subsystem and associated chassis
commands. This is not an inherent tree. Note that an arrow from block foo to block bar means
that foo depends on bar.

```mermaid
graph TD;
    Remote[Remote - D];
    Mpu6500[Mpu6500 - D];
    Can[Can - D];
    CanRxHandler[CanRxHandler - D];
    DjiMotorTxHandler[DjiMotorTxHandler - D];
    CommandScheduler[CommandScheduler - D];
    ControlOperatorInterface[ControlOperatorInterface - D];
    CommandMapper[CommandMapper - D];
    DjiMotor[DjiMotor - DO];
    Subsystem[Subsystem - S];
    Command[Command - C];
    ChassisSubsystem[ChassisSubsystem - S];
    ChassisDriveCommand[ChassisDriveCommand - C];
    ChassisAutorotateCommand[ChassisAutorotateCommand - C];
    ChassisWiggleCommand[ChassisWiggleCommand - C];
    CanRxHandler-->Can;
    DjiMotorTxHandler-->Can;
    ControlOperatorInterface-->Remote;
    CommandMapper-->Remote;
    DjiMotor-->DjiMotorTxHandler;
    DjiMotor-->CanRxHandler;
    Subsystem-->CommandScheduler;
    Command-->CommandScheduler;
    Command-->CommandMapper;
    ChassisSubsystem-->Subsystem;
    ChassisSubsystem-->DjiMotor;
    ChassisWiggleCommand-->Command;
    ChassisWiggleCommand-->Mpu6500;
    ChassisWiggleCommand-->ChassisSubsystem;
    ChassisWiggleCommand-->ControlOperatorInterface;
    ChassisAutorotateCommand-->Command;
    ChassisAutorotateCommand-->Mpu6500;
    ChassisAutorotateCommand-->ChassisSubsystem;
    ChassisAutorotateCommand-->ControlOperatorInterface;
    ChassisDriveCommand-->Command;
    ChassisDriveCommand-->ChassisSubsystem;
    ChassisDriveCommand-->ControlOperatorInterface;
```

Note the following states:
- Drivers (labeled D in the diagram above): These interact with hardware and device objects.
There is only one instance created while running on hardware, which is initialized once on startup.
    - The CommandScheduler and CommandMapper are two special drivers. They do not interact with
    hardware, but instead interact with Subsystems and Commands.
- Device Objects (labeled DO in the diagram above): These are owned by a particular subsystem and
are a way for the Subsystem or Command to interact with a Driver. An example would be a motor,
which is owned by a Subsystem and interacts with a motor manager.
- Subsystems (labeled S in the diagram above): These are user defined and particular to a robot.
They interact with device objects or directly with drivers.
- Commands (labeled C in the diagram above): These know about all of the above states and can
interact with all of them freely.

## Code implementation

### HALDrivers

Now that an architecture has been laid out, let us consider how this is implemented. First off,
consider the `HALDrivers` class. As noted above, this is the central location for singletons. This
is partially defined as follows:

```cpp
class HALDrivers
{
public:
    static can::Can can;
    ...
    static motor::DjiMotorTxHandler<HALDrivers> djiMotorTxHandler;
};  // class HALDrivers
```

As you can see, this class stores static instances of all the singletons. This is done for
optimization and stability purposes as opposed to allocating these drivers dynamically. Also note
that certain drivers are templated on the `HALDrivers` class. Why this is done is explained below.

### Drivers without dependencies

In the `HALDrivers` class, certain classes are templated and certain ones are not. The ones that
are not need no linkages to other drivers. The `Can` class, for example, does not depend on any
other drivers. Instead it interacts with modm HALs.

### Drivers with dependencies

The DjiMotorTxHandler, on the other hand, does rely on other drivers. Instead of using the
`HALDrivers` class globally, for unit testing it is necessary to pass in a particular instance of
the `HALDrivers` class to a particular driver. One option would be pass a pointer to the
`HALDrivers` class to every object that requires it. Instead, our codebase
utilizes C++ duck typing with template classes. Consider the `DjiMotorTxHandler`, partially
completed below:

```cpp
template <typename Drivers>
class DjiMotorTxHandler
{
public:
    ...
    void processCanSendData()
    {
        ...
        if (Drivers::can.isReadyToSend(can::CanBus::CAN_BUS1))
        {
            Drivers::can.sendMessage(can::CanBus::CAN_BUS1, can1MessageLow);
            Drivers::can.sendMessage(can::CanBus::CAN_BUS1, can1MessageHigh);
        }
        ...
    }
    ...
};  // class DjiMotorTxHandler
```

I'm not going to go into how templates work here, but in short, since `can` is a static member
of the `HALDrivers` class, if we pass in `HALDrivers` to the `DjiMotorTxHandler`, the template
parameter `Drivers` is replaced with `HALDrivers` and the evaluation of functions such as
`isReadyToSend` succeed since it is a member of `can`. It is important to realize that the
`Drivers` template parameter **is not** the same as the `HALDrivers` class. It is just a template
parameter, which means it's a stand-in for another type name.

The key here is that we can choose the type of drivers object at compile time, to avoid passing
references or pointers. This allows us the versatility to use _fake_ drivers in our test environments,
but use the real ones when running on-robot. It also means we can avoid the difficulties of static
global variables.
same template concept is applied to the device objects, subsystems, and commands.

### Mocking components of the drivers architecture

Removing global references allows for unit tests to be easily written for an isolated driver. Suppose
you wanted to write unit tests for the `DjiMotorTxHandler` class and you want to mock the `Can`
class. To do so, simply declare a new test drivers class that has static members of the classes
that the `DjiMotorTxHandler` require, with a custom `CanMock` class with the name `can`, which
will replace the `Can` class.

```cpp
class DjiMotorTxHandlerDriversMock
{
public:
    static aruwlib::gpio::Leds leds;
    static CanMock can;
    static aruwlib::errors::ErrorController<DjiMotorTxHandlerDriversMock> errorController;
};  // class DjiMotorTxHandlerDriversMock
```

Also included in the mock class are the vanilla `ErrorController` and `Leds` classes because the
`DjiMotorTxHandler` requires the `ErrorController` and the `ErrorController` requires the `Leds`
class.

_**NOTE:** The name of the driver in a mock class is very important. It **must** be the same as
that in the HALDrivers class in order for duck typing to work properly and your program to compile._

The `CanMock` class can then look something like this:

```cpp
class CanMock
{
public:
    void sendMessage(aruwlib::can::CanBus bus, const modm::can::Message &message)
    {
        // do something with the bus and message
    }
    ...
    // The rest of the implementation
};  // class CanMock
```

What is interesting here is that the `CanMock` class **does not** have to extend the `Can`
class. This is optional, however if you are only mocking one function, it is easy to just extend
the driver you are mocking, add the `mockable` macro to the front of the function you would like
to override (see `mock_macros.hpp`), and then extend the driver and override the function. And
partial example of this with the `CanMock` and `Can` classes is below.

Below we are overriding the `sendMessage` function.

```cpp
#include "mock_macros.hpp"  // contains the "mockable" macro

class Can
{
    ...
    // this function is now virtual when running in the simulator env
    mockable bool sendMessage(CanBus bus, const modm::can::Message &message);
    ...
};  // class Can
```

```cpp
class CanMock : public aruwlib::can::Can
{
public:
    void sendMessage(aruwlib::can::CanBus bus, const modm::can::Message &message) override
    {
        // do something with the bus and message
    }
    ...
    // The rest of the implementation
};  // class CanMock
```

Now that you have a class that fulfills the requirements of a `Can` class that has custom mock
code in addition to a custom drivers class, the `DjiMotorTxHandlerDriversMock`, you may create
a `DjiMotorTxHandler`, passing in the mock drivers class as a template parameter, like so:

```cpp
DjiMotorTxHandler<DjiMotorTxHandlerDriversMock> txHandlerTest;
