This project is still WIP

Below is a partial diagram of the current drivers architecture. This diagram is heavily simplified
but includes the main pieces for controlling motors and scheduling. This also includes the
chassis subsystem and a couple of associated chassis commands. This is not an inheritance tree.
Note that an arrow from block foo to block bar means that foo depends on bar.

```mermaid
graph TD;
    Can(Can<br><Driver>);
    CanRxHandler(CanRxHandler<br><Driver>);
    DjiMotorTxHandler(DjiMotorTxHandler<br><Driver>);
    CommandScheduler(CommandScheduer<br><Driver>);
    DjiMotor((DjiMotor<br><Driver Object>));
    ChassisSubsystem[ChassisSubsystem<br><Subsystem>];
    ChassisDriveCommand[ChassisDriveCommand<br><Command>];
    ChassisAutorotateCommand[ChassisAutorotateCommand<br><Command>];
    CanRxHandler-->Can;
    DjiMotorTxHandler-->Can;
    DjiMotor-->DjiMotorTxHandler;
    DjiMotor-->CanRxHandler;
    ChassisSubsystem-->DjiMotor;
    ChassisSubsystem-->CommandScheduler
    ChassisAutorotateCommand-->ChassisSubsystem;
    ChassisAutorotateCommand-->CommandScheduler;
    ChassisDriveCommand-->ChassisSubsystem;
    ChassisDriveCommand-->CommandScheduler;
```

Note the following distinctions in architecture made in the diagram above:
- Drivers (labeled &lt;Driver&gt; in the diagram above): These interact with hardware and device objects.
There is only one instance created while running on hardware, which is initialized once on startup.
    - The CommandScheduler and CommandMapper are two special drivers. They do not interact with
    hardware, but instead interact with Subsystems and Commands.
- Device Objects (labeled &lt;Driver Object&gt; in the diagram above): These are owned by a particular subsystem and
are a way for the Subsystem or Command to interact with a Driver. An example would be a motor,
which is owned by a Subsystem and interacts with a motor manager.
- Subsystems (labeled &lt;Subsystem&gt; in the diagram above): These are user defined and particular to a robot.
They interact with device objects or directly with drivers.
- Commands (labeled &lt;Command&gt; in the diagram above): These know about all of the above states and can
interact with all of them freely.
