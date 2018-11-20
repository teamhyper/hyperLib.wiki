# Commands
Our design philosophy is to have each subsystem provide small, simple
commands, and then compose them to make more complex routines.  For
the former, HYPERLib provides the `QuickCommand` class to reduce the
amount of boiler-plate around simple one-liners and common patterns
like PID setpoints.  For the latter, we have `CommandBuilder`, which
functions like an improved `CommandGroup`, but adds control flow like
`if`, `for`, and `while`, improved syntax for nesting parallel
commands, and controlling the termination of parallel commands with
`release`.

Part of this philosophy means separating out *what* a command does
from the issues of *when* and *for how long* it does it.  For example,
`QuickCommand.continuous` makes a command that runs the same code
repeatedly until it is canceled.  By combining this with a `waitFor`
in parallel, this can be adapted to run until an arbitrary condition
is met.  In practice, this means that a subsystem typically has
several methods returning `continuous` commands, representing the
various modes the subsystem can be in (e.g. lifting up, lifting down,
holding in place, holding at various PID set points, etc.).  These are
then either bound to buttons on the OI, or built into more complex
commands elsewhere.

## Building Simple Commands
The `QuickCommand` class provides utility methods to create common
types of commands from lambda expressions.  The ones most commonly
used on their own are

- `continuous`: Run the given code in a loop until the command is
  interrupted.  This is the first thing you should reach for when
  building "basic" commands like driving, running motors, and even
  stopping.  For example:
  ```{java}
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
- `oneShot`: Run the given code once and then finish.  This is mainly
  useful for miscellaneous tasks which do not require a subsystem,
  like turning a camera on/off, or toggling a setting.
  ```{java}
  // Silly example.  null = doesn't require a subsystem
  Command sayHello = QuickCommand.oneShot(null, () -> System.out.println("Hello!"));
  // More realistic, assuming there's an object called `camera` with a
  // method called `setExposureLow`.
  Command setExposureLow = QuickCommand.oneShot(null, camera::setExposureLow);
  ```
- `pidMove`: Move a given PIDController to a set point.  Depending on
  the options passed, this either executes indefinitely, holding the 
## Declarative Operator Interface
Define OI declaratively.  No redundancy.  Generate diagrams.
Verification.
## Robot Map
Diagrams and verification.  No change to running code.
## Preferences
PreferenceSet.  Logically group preferences.  Built-in preference
groups for PID tuning, and OpenCV Scalars.
## Autonomous
Autonomous strategy vs. routines.  Auto preferences.  Integration with
AutoViewer shuffleboard plugin.  
## Drive utilities
Polymorphic drive params.  (IMO this could use some work).
