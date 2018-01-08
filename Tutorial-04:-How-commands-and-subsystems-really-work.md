This is probably the most important page on this Wiki.  Every time you
want to add any capabilities to the robot, you need to think about
this stuff.  Misunderstanding how WPILib handles commands is a very
common source of bugs and frustration.  If you're ever in a situation
where multiple commands aren't stopping/starting when you expect, two
command are interacting in a strange way, or your autonomous mode
refuses to do what you want, come back to this page and think
carefully about what's happening.

# Commands
As we've seen in the previous tutorial, Commands let the robot perform
multiple tasks simultaneously (controlling a lifter and driving).  I
encourage you to think about how you could code that if I just handed
you a `main()` method to fill in.

One solutoin would be to have a big loop, where you check every
possible thing the robot might need to do, and work a bit on it.  For
example:

```
while the robot is enabled:
    if the drive button is down:
	    set the drive motors according to joysticks
	else:
	    stop the drive motors
	
	if the liftUp button is down:
	    set the lifter to go up
	else if the liftDown button is down:
		set the lifter to go down
	else:
		stop the lifter
	
	... and so on, for every possible thing the robot might do ...
```

So far, our robot only does a few simple things, so this isn't
unreasonable.  However, this list could quickly get hard to maintain,
as the list of our robot's cababilities grows.

(Aside: If you know what a thread is, you might wonder if the solution
is to run independent parts of the code on different threads.  If you
know a bit more about threads, you know that communicating between
threads can be a messy business.  While there are a few places where
threads get used in WPILib/HYPERLib, we do *not* use threads for
running multiple commands simultaneously.  All commands run on a
single thread.)

Here's an idea: maintain a list of tasks we're currently running.
Then we just repeatedly loop through the list, and do a little bit of
work on each one.  We also need to check periodically if we need to
add any new tasks (e.g. because a button got pressed) or if we need to
remove any old tasks (either because it finished, or because some
other "conflicting" command kicked it off, as we'll discuss later).

In order to make this work, we need a class for "task".  This class
needs to have a method for "do a little bit of work", and it also
needs a method to check if it's done.  To code a specific task, we
should be able to *extend* this class, and *override* these methods to
define what "doing a little bit of work" means, and how we check if
we're done.

WPILib has such a class, and it is called `Command`.  It looks
something like this:

```java
public abstract class Command {
    // Do a little bit of work (by default: do nothing)
    protected void execute() {};
	// Check if we're done
    protected abstract boolean isFinished();
	
	// Lots of other stuff that doesn't matter for now.
}
```

(If you're not familiar with the `abstract` keyword: it just means
that there is no implementation for `isFinished` by default.  It's
impossible to make a generic command with `new Command()`.  You have
to extend it, and override `isFinished`.)

## How does this work in HYPERLib?

In the "old days" (2015 and before), this is exactly what we would do.
For every command we wanted to code, we would define a new subclass of
`Command`.  The problem is, you get stuff like this:

![Too many commands!](https://github.com/teamhyper/hyperLib/wiki/attachments/too_many_commands.png)
