During the build season, programmers often have down-time, when the
code for the robot is outlined, but a physical robot is still weeks
away.  This is a great time for students to experiment with new ideas,
that either enhance our abilities, or just makes the
programming/testing workflow more efficient.  More importantly,
students can learn a lot from digging deaper into a particular part of
the code.  Here are some ideas for projects to work on.

# Generic Subsystems

Nearly every year, we have some sort of lifter or arm, that needs to
move to a set of fixed positions.  This consists of a motor and an
encoder.  For example, in Recycle Rush, we had both a tote lifter and
container lifter that worked this way.  In Stronghold, we had a
shooter that could tilt up and down, as well as a bar that could tilt
up and down.  The 2018 game will likely have something like this,
either for manipulating power cubes or for climbing.  It would be nice
if we had a generic class we could extend for such subsystems.

Work on this project could procede as follows:
1. Look through previous years code, to see what features are common
   to multiple years' robots.  Decide on what use-cases your class
   should cover (e.g. should you be able to use a potentiometer
   instead of an encoder?), and what features it should provide.
2. Based on what you decided in step 1, write down a list of
   public/protecteced methods that your class will provide.
3. Create a new branch in hyperLib and write an implementation for
   your class.
4. Test your class with previous years' robots.  The 2016 bot is
   already set up to use HYPERLib, so you can modify that code
   directly.  For the 2015 bot, you should just clone the quickstart
   project and work from there.
5. If any problems arose in step 4, consider redesigning your class
   to make it easier to use.
6. If everything works well, show an adult, and we can merge your code
   into the master branch of hyperLib.
