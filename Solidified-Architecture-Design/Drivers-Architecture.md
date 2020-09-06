This page is designed to walk through how to interact with the codebase's drivers architecture.

Before reading this, you should get familiar with the command/subsystem framework. See aruw-edu's
[tank drive curriculum](https://gitlab.com/aruw/controls/aruw-edu/-/wikis/MCB-Exercises/Curriculum-Tank-Drive#code-architecture)
for a simple overview of this portion of the codebase.

[[_TOC_]]

## Overview

The concept of a centralized list of usable "drivers" stems from the clutter that comes from
global interface instances. In the same way that Java has a global `System.out` stream to
let you print without first constructing an output object, our embedded systems need ways to
interact with many types of outside devices. In general, we refer to these as "Input/Output"
(I/O) interfaces. For example, turning an LED on or off would be a type of I/O, as is controlling
a motor or reading a sensor. These interfaces are called global since all other parts of the
codebase interact with the single instance of this interface. In some embedded devices, it is
common for an interface to store a global instance of itself that all other parts of the code
uses. This becomes cluttered and overwhelming when many global instances are introduced and
stored in separate locations. The issues with this system become especially clear when attempting
to integrate all the global instances into a unit test environment.

The main drivers class present in this codebase is a container which stores static, global
instances of common hardware and architecture interfaces. Members of this class are intended to be
singletons, meaning only one instance of each exists in the system; furthermore, the expectation
is that they are instantiated (statically!) once when the system starts and remain until we shut
down. All interfaces in this class are used to interact directly with single hardware or
architecture components.

## How the codebase is set up to interface with the drivers class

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

### Drivers without and without dependencies

In the `HALDrivers` class, certain classes are templated and certain ones are not. The ones that
are not templated do not depend on other drivers. The `Can` class, for example, does not depend on
any other drivers. Instead it interacts with [modm](../Definitions#modm) [HALs](../Definitions#hardware-abstraction-layer-hal).

The `DjiMotorTxHandler`, on the other hand, does rely on other drivers. Instead of using the
`HALDrivers` class globally, for unit testing it is necessary to pass in a particular instance of
the `HALDrivers` class to a particular driver. One option would be pass a pointer to the
`HALDrivers` class to every object that requires it. Instead, our codebase utilizes C++ template
classes. Consider the `DjiMotorTxHandler`, partially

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

Since `can` is a static member of the `HALDrivers` class, if we pass in `HALDrivers`
to the `DjiMotorTxHandler`, the template parameter `Drivers` is replaced with `HALDrivers` and
the evaluation of functions such as `isReadyToSend` succeed since it is a member of `can`. It is
important to realize that the `Drivers` template parameter **is not** the same as the `HALDrivers`
class. It is just a template parameter, which means it's a stand-in for another type name.

The key here is that we can choose the type of drivers object at compile time, to avoid passing
references or pointers. This allows us the versatility to use _fake_ drivers in our test
environments, but use the real ones when running on-robot. It also means we can avoid the
difficulties of static global variables. same template concept is applied to the device objects,
subsystems, and commands.

### Mocking components of the drivers architecture

Removing global references allows for [unit tests](../Definitions#unit-tests) to be easily written for an isolated driver.
Suppose you would like to write unit tests for the `DjiMotorTxHandler` class. Out of necessity, you
need to mock the `Can` class. Instead of passing `HALDrivers` as a template parameter to
`DjiMotorTxHandler`, we can pass a custom drivers class that has a "fake" driver. The
`DjiMotorTxHandler` will use it as if it were a real driver. Since we are mocking the member named
`can`, we create a mock class called `CanMock` that we put in the custom drivers class as seen
below.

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

_**NOTE:** The name of the driver in a mock class is very important. It **must** be the same as that
in the `HALDrivers` class in order for templating to work properly and your program to compile._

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

What is interesting here is that the `CanMock` class **does not** have to extend the `Can` class.
This is optional, however if you are only mocking one function, it is recommended you do so. This
can be done by extending the driver you are mocking, add the `mockable` macro to the front of the
function you would like to override (see `mock_macros.hpp`), and then override the function. A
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

You now have a class that fulfills the requirements of a `Can` class that has custom mock
(`CanMock`) and drivers code (`DjiMotorTxHandlerDriversMock`). Now you can create a
`DjiMotorTxHandler`, passing in the mock drivers class as a template parameter, like so:

```cpp
DjiMotorTxHandler<DjiMotorTxHandlerDriversMock> txHandlerTest;
```

Now if you call `txHandlerTest.processCanSendData()`, when the call the `sendMessage` occurs,
the `DjiMotorTxHandler` will call `CanMock`'s `sendMessage` function, allowing us to validate
the message that the `DjiMotorTxHandler` sends.
