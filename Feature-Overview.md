# Commands
Our design philosophy is to have each subsystem provide small, simple
commands, and then compose them to make more complex routines.  For
the former, HYPERLib provides the
[`QuickCommand`](https://teamhyper.github.io/hyperLib/doc/release/v0.4.0-2018-compat/org/hyperonline/hyperlib/QuickCommand.html)
class to reduce the amount of boiler-plate around simple one-liners
and common patterns like PID setpoints.  For the latter, we have
[`CommandBuilder`](https://teamhyper.github.io/hyperLib/doc/release/v0.4.0-2018-compat/org/hyperonline/hyperlib/CommandBuilder.html),
which functions like an improved `CommandGroup`, but adds control flow
like `if`, `for`, and `while`, improved syntax for nesting parallel
commands, and controlling the termination of parallel commands with
`release`.

Part of this philosophy means separating out *what* a command does
from the issues of *when* and *for how long* it does it.  For example,
`QuickCommand.continuous` makes a command that runs the same code
repeatedly until it is canceled.  By combining this with a `waitFor`
in parallel, this can be adapted to run until an arbitrary condition
is met.  If the same command were bound to a button on the OI using
`@WhileHeld`, it would run until the button is released.  If instead
it were bound using `@WhenPressed`, it would run indefinitely, only
stopping when another command is issued to the same subsystem.

In practice, this means that a subsystem typically has several methods
returning `continuous` commands, representing the various modes the
subsystem can be in (e.g. lifting up, lifting down, holding in place,
holding at various PID set points, etc.).  These are then either bound
to buttons on the OI, or built into more complex commands elsewhere.

## Building Simple Commands
The `QuickCommand` class provides utility methods to create common
types of commands from lambda expressions.  The ones most commonly
used on their own are

-
  [`continuous`](https://teamhyper.github.io/hyperLib/doc/release/v0.4.0-2018-compat/org/hyperonline/hyperlib/QuickCommand.html#continuous(edu.wpi.first.wpilibj.command.Subsystem,java.lang.Runnable)):
  Run the given code in a loop until the command is
  interrupted.  This is the first thing you should reach for when
  building "basic" commands like driving, running motors, and even
  stopping.  For example:
  ```java
  public class MyLifter extends Subsystem {
      private SpeedController myMotor;
      /* ... */
      public Command forwardCmd() {
          return QuickCommand.continuous(this, () -> myMotor.set(1.0));
      }
      public Command reverseCmd() {
          return QuickCommand.continuous(this, () -> myMotor.set(-1.0));
      }
      public Command stopCmd() {
          return QuickCommand.continuous(this, () -> myMotor.set(0.0));
      }
  }
  ```
  
-
  [`oneShot`](https://teamhyper.github.io/hyperLib/doc/release/v0.4.0-2018-compat/org/hyperonline/hyperlib/QuickCommand.html#oneShot(edu.wpi.first.wpilibj.command.Subsystem,java.lang.Runnable)):
  Run the given code once and then finish.  This is mainly
  useful for miscellaneous tasks which do not require a subsystem,
  like turning a camera on/off, or toggling a setting.
  ```java
  // Silly example.  null = doesn't require a subsystem
  Command sayHello = QuickCommand.oneShot(null, () -> System.out.println("Hello!"));
  // More realistic, assuming there's an object called `camera` with a
  // method called `setExposureLow`.
  Command setExposureLow = QuickCommand.oneShot(null, camera::setExposureLow);
  ```
  
-
  [`pidMove`](https://teamhyper.github.io/hyperLib/doc/release/v0.4.0-2018-compat/org/hyperonline/hyperlib/QuickCommand.html#pidMove(edu.wpi.first.wpilibj.command.Subsystem,edu.wpi.first.wpilibj.PIDController,double,boolean)):
  Move a given PIDController to a set point.  Depending on the options
  passed, this either executes indefinitely, actively holding the set
  point, or it stops as soon as the set point is reached.  If you're
  not sure which to use, you're first guess should be to hold
  indefinitely.  If you want to do something after the PID is in
  place, you can always `waitFor` the setpoint to be reached in
  parallel.

## Combining Commands with `CommandBuilder`

# Declarative Operator Interface
HYPERLib provides annotations that allow you to define the operator
interface *decalaritively*.  This means that the code looks like a
configuration file that specifies how the OI is layed out, rather than
a sequence of instructions to run.  The OI is handled by the `OI`
class provided by HYPERLib.  The constructor to this class takes as
input a *class*, called the *OI map*, whose contents define the layout
of the OI.

## Declaring the OI Map
The OI map contains an inner class for each joystick,
annotated with a `@MapJoystick` annotation.  Each of these contains
several commands as instance variables, which are annotated either by
`@WhenPressed`, `@WhenReleased`, or `@WhileHeld`.  For example:
```java
public class OIMap {
    @MapJoystick(port = 0, role = Role.LEFT_DRIVER_JOYSTICK, type = Type.LOGITEX_2_AXIS)
    public static class LeftDriver {
        // In this example, these functions return oneShot's which
        // change the value of some boolean, and do NOT require any
        // subsystem (so they don't interrupt driving).
        // This has the effect of driving slow while button 1 is held.
        @WhenPressed(1) public final Command slowMode = Robot.driving.slowModeCmd();
        @WhenReleased(1) public final Command fastMode = Robot.driving.fastModeCmd();
    }
    
    @MapJoystick(port = 1, role = Role.RIGHT_DRIVER_JOYSTICK, type = Type.LOGITEX_2_AXIS)
    public static class RightDriver {
        // This joystick has not commands on its buttons, but we
        // still want to declare it so that we can read its position
        // for driving.
    }

    @MapJoystick(port = 2, role = Role.LEFT_OPERATOR_JOYSTICK, type = Type.LOGITECH_2_AXIS)
    public static class LeftOperator {
        @WhileHeld(1) public final Command liftUp = Robot.lifter.liftUpCmd();
        @WhileHeld(2) public final Command liftDown = Robot.lifter.liftDownCmd();
        @WhenPressed(3) public final Command shoot = Robot.shooter.shootCmd();
    }
}
```

## Initializing the OI
Initializing the OI takes two steps: creating the OI object and
joysticks, and then creating the commands.  We want to do the first as
early as possible, so other code can reference the joysticks, but we
want to make the Commands as late as possible, since they typically
reference subsystems and other parts of the robot code.  The
`HYPERRobot` provides some abstract methods to take care of the
ordering for you:
```java
public class Robot extends HYPERRobot {
    public static final OI oi;
    
    @Override
    protected void initOI() {
        oi = new OI(OIMap.class);
    }
    
    @Override
    protected void initCommands() {
        oi.initCommands();
    }
    
    /* ... other overrides ... */
}
```

## Validation and Diagrams
HYPERLib also provides support for validating the OI and generating
diagrams of the controls.  As we move to gradle, we're working on
getting this to run automatically as part of the build process.  There
are many other possibilities as well.  For example, we could generate
the diagrams on the robot and host them over HTTP, so the driver
station can display them automatically.

# Robot Map
HYPERLib also provides support for a *Robot Map File*, which is just a
class with a collection of constants for each port number used,
together with annotations to mark what type of port each constant is.
HYPERLib can validate this file and generate a wiring diagram, just as
it can with the OI Map.  This doesn't affect the execution of the code
in any way; it's just a handy bookkeeping device.  This page will be
updated when the Gradle script to make this happen is done.

As a real-life
example:
```java
public class RobotMap {
    public static class DriveTrain {
        @Port(type = Type.PWM) public static final int LEFT_MOTOR = 0;
        @Port(type = Type.PWM) public static final int RIGHT_MOTOR = 1;
        @Port(type = Type.RELAY) public static final int LIGHTS = 3;
    }

    public static class Collector {
        @Port(type = Type.PWM) public static final int MOTOR = 6;
        @Port(type = Type.DIO) public static final int DOWN_SWITCH = 7;
    }

    public static class WheelyBar {
        @Port(type = Type.PWM) public static final int LIFT_MOTOR = 7;
        @Port(type = Type.ANALOG) public static final int POT = 0;
    }

    public static class Shooter {
        @Port(type = Type.PWM) public static final int WHEEL_MOTOR = 2;
        @Port(type = Type.PWM) public static final int ANGLE_MOTOR = 3;
        @Port(type = Type.PWM) public static final int HOLDER_SERVO = 4;
        @Port(type = Type.PWM) public static final int TRIGGER_SERVO = 5;
        @Port(type = Type.DIO) public static final int ENCODER_A = 8;
        @Port(type = Type.DIO) public static final int ENCODER_B = 9;
    }

    public static class Climber {
        @Port(type = Type.RELAY) public static final int POLE_MOTOR = 2;
        @Port(type = Type.RELAY) public static final int WINCH_MOTOR = 1;
        @Port(type = Type.DIO) public static final int POLE_ENCODER_A = 1;
        @Port(type = Type.DIO) public static final int POLE_ENCODER_B = 2;
        @Port(type = Type.DIO) public static final int WINCH_ENCODER_A = 4;
        @Port(type = Type.DIO) public static final int WINCH_ENCODER_B = 5;

    }
}
```
![Wiring Diagram](https://github.com/teamhyper/hypercode2016/raw/3dc8386db812bb01f83c466599592efa9a74d633/hypercode2016/diagrams/wiring.png)

## Preferences
PreferenceSet.  Logically group preferences.  Built-in preference
groups for PID tuning, and OpenCV Scalars.
## Autonomous
Autonomous strategy vs. routines.  Auto preferences.  Integration with
AutoViewer shuffleboard plugin.  
## Drive utilities
Polymorphic drive params.  (IMO this could use some work).
