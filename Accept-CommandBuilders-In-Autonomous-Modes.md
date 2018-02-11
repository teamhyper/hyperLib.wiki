This is a proposal for a pretty minor change in the way we structure
the code for autonomous modes.  Typically, an autonomous mode is
coded in a method that returns a `Command` object, which it creates
using a `CommandBuilder`.  When the robot starts up, we run all these
methods to create commands for every possible autonomous routine.  I
propose that we instead write methods that take `CommandBuilder`
objects as a parameter, and return void.  At the start of the match,
we don't run any of these methods, we just store them in a
`SendableChooser` object to the dashboard.  When we select one, that's
when we build the command and run it.

# What are the benefits of this change?

 - Since we build the command at the start of auto, not at robot
   startup, we can modify preference values without having to restart,
   and without having to pass preference objects around.  This also
   means that we can read game-specific data, (the position of the
   switches) when the command is built, without having to use
   conditional commands.
 - When we compose multiple small auto routines into a larger one, we
   only have one CommandBuilder object that we pass around.  This
   doesn't have any immediate benefit, but it allows us to make
   `CommandBuilder` a bit smarter in the future, since it can be aware
   of the entire routine.
 - The syntax for building routines is shorter, since you don't need
   to create a `CommandBuilder` object yourself or build the command
   at the end.  For control flow, like `if`, `for`, `while`, and
   `parallel`, the syntax also becomes neater.  See the examples
   below.
 - Since auto routines no longer construct `CommandBuilder`s
   themselves, we can make `CommandBuilder` and interface, and use a
   bit of polymorphism.  This could be useful for testing and
   debugging.  It could also be useful for implementing `if`, `while`,
   and `parallel`.

# What do these changes look like?

## Writing Auto Routines

For example, if we take one of the auto routines from the 2017 game:

```java
public Command gearsOutsideTimerBlue() {
    return new CommandBuilder()
        .sequential(AutoDrive.backwardCmd(m_wallSpeedOutsideBlue), m_wallTimeOutsideBlue.get())
        .sequential(AutoDrive.leftCmd(m_rotSpeedOutsideBlue), m_rotTimeOutsideBlue.get())
        .sequential(AutoDrive.backwardCmd(m_pegTimeTimerOutsideBlue), m_pegTimeTimerOutsideBlue.get())
        .build();
}
```

My proposal is to change this to

```java
public void gearsOutsideTimerBlue(CommandBuilder builder) {
    builder.sequential(AutoDrive.backwardCmd(m_wallSpeedOutsideBlue), m_wallTimeOutsideBlue.get());
    builder.sequential(AutoDrive.leftCmd(m_rotSpeedOutsideBlue), m_rotTimeOutsideBlue.get());
    builder.sequential(AutoDrive.backwardCmd(m_pegTimeTimerOutsideBlue), m_pegTimeTimerOutsideBlue.get());
}
```

## Using Auto Routines

Before, we would put all our autonomous routines in a
`SendableChooser<Command>`, and then run the command chosen when auto
starts:

```java
// On startup
SendableChooser<Command> autoChooser = new SendableChooser<>();
autoChooser.addDefault("Baseline", driveToBaseline());
autoChooser.addObject("Gear, Center (vision)", gearsVisionCenter());
// ... Add more commands

// Later, when auto starts:
Command autoCommand = autoChooser.getSelected();
autoCommand.start();
```

Instead, we would do something like this:
```java
// On startup
SendableChooser<Consumer<CommandBuilder>> autoChooser = new SendableChooser<>();
autoChooser.addDefault("Baseline", this::driveToBaseline);
autoChooser.addObject("Gear, Center (vision)", this::gearsVisionCenter);
// ... Add more commands

// Later, when auto starts:
Consumer<CommandBuilder> autoMethod = autoChooser.getSelected();
CommandBuilder builder = new CommandBuilder();
autoMethod.accept(builder);
Command autoCommand = builder.build();
autoCommand.run();
```
If you're not familiar with `Consumer<T>`, it's just an interface
which has one method, `accept(T t)`, that returns void.  It's an
example of a functional interface, so passing `this::driveToBaseline`
automatically creates a `Consumer<CommandBuilder>`, whose accept
method runs `driveToBaseline`.

This code is a bit longer than it was before, but it's something we
only write once, and we can stash it into hyperLib and forget about it.

# Composing Routines

If you want to put multiple auto routines together, the syntax for
that is now shorter.  For example:

```java
public void mySmallerRoutine(CommandBuilder builder) {
    // Do some stuff
}

public void myLargerRoutine(CommandBuilder builder) {
    // Do some stuff before the subroutine
    builder.sequential(foo);
    // Time to call the subroutine
    mySmallerRoutine(builder);
    // Now so some stuff after
    builder.sequential(bar);
}
```

# Parallel Routines

TODO.  Basically, you just need to add one more overload for parallel
that takes a `Consumer<CommandBuilder>`.
