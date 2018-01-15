On some Linux setups, both shuffleboard (the new dashboard for 2018)
and OutlineViewer crash on startup.  If you run it from the command
line with `java -jar shuffleboard.jar` then you should see a segfault.
If you click on it, it may just not start up and leave you confused.

There is an issue about this
[here](https://github.com/wpilibsuite/shuffleboard/issues/361).
Unfortunately the fix requires renaming code that some C++ teams use
on their bot, so it will have to wait until next year.  In the
meantime, here are two jars with the fix:
- [shuffleboard](https://github.com/teamhyper/hyperLib/wiki/attachments/shuffleboard.jar)
- [OutlineViewer](https://github.com/teamhyper/hyperLib/wiki/attachments/OutlineViewer.jar)

Just stick these in `~/wpilib/tools`, overwriting the existing ones
(remember to set `chmod +x`) and everything should work as normal.
Message @blucoat on slack if you need an updated one, or if you have
any other questions.

