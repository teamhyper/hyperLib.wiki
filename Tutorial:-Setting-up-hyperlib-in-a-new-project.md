This tutorial will guide you through the process of creating a new robot project in eclipse and setting it up to use hyperLib.  I'm assuming you already have eclipse installed, along with the latest version of the WPILib plugin.  The page looks long, but that's only because I've tried to add images for every little detail.  Really, there are only a few steps.

Alternatively, you can download a [ready-made eclipse project](https://github.com/teamhyper/hyperLib/wiki/attachments/hello_hyperlib.zip), and edit from there.  (In eclipse, `File > Import > General > Existing Projects into Workspace`.  Select archive file, and browse to where you downloaded the zip.

# Download hyperLib

You can get hyperLib as a jar file from [our releases page](https://github.com/teamhyper/hyperLib/releases).  As of writing, the latest release is 0.2.1.  You will want to download two files: `hyperlib-x.y.z.jar` and `hyperlib-x.y.z-sources.jar`.  While only the first one is really necessary, the second one will let eclipse see hyperlib's source (including javadoc comments) and improve your editing experience.

While eclipse will show you documentation while you edit, you may also want to check out the online documentation.  Documentation for version 0.2.1 is at https://teamhyper.github.io/hyperLib/doc/release/v0.2.1/.  Replace v0.2.1 with whatever version number you downloaded.

# Create a new project

Creating a project isn't any different from if you weren't using hyperLib.  In eclipse, select `File > New > Other`.  Then select `Robot Java Project`.  Fill out the rest of the dialogues as you like.  I recommend picking `Command-Based Robot`, but as far as I know the only difference between these options is what default code it generates.

![](http://imgur.com/lsto9Si.png)
![](http://imgur.com/MHCWe3E.png)

At this point you should have a project in eclipse, with some default code generated. (You may not see the `.classpath` and `.project` files.  Don't worry about it.)

![](http://imgur.com/7iv62h4.png)

# Add hyperLib to your project

Now, we need to add the hyperLib library to your project.  WPILib has one method they recommend of installing libraries to your system, but we don't use that for a few reasons.  To keep things straight, it's easier to install the library to the project you're working on.

Setting up the library is three steps:
- Copy the jar files into your project
- Tell ant about the new libraries (by editing build.properties)
- Tell eclipse about the new libraries (by adding them to eclipse's build path)

Ant is what actually builds your project when you deploy, but eclipse is what will check for errors, offer code suggestions, etc. as you type.  If eclipse shows no errors but your build fails, check ant is set up right.  If your code runs fine but eclipse complains, check eclipse's build path.

## Copy the jars over

Create a new folder in your project called `lib`.

![](http://imgur.com/CCKsN8n.png)

Now copy the two jars you downloaded into this folder.  An easy way to do this is to open the lib folder in your system's file explorer, by right-clicking on `lib` and selecting `Show in > System Explorer`.

![](http://imgur.com/6og90OY.png)

After copying the jars in, refresh the project explorer (F5), and you should see eclipse recognize them.

![](http://imgur.com/G6RpDgA.png)

## Tell Ant about hyperLib

This one is easy.  Add the following line to the file `build.properties`:
   
    userLibs.dir=${basedir}/lib

![](http://imgur.com/6PbJe0R.png)

Note: to save yourself headaches in the future, make sure not to put an extra "/" at the end of the line (`lib`, not `lib/`).  This causes a bug with deploying native libraries.

## Tell Eclipse about hyperLib

In the project explorer, right-click `hyperlib-x.y.z.jar` (the normal one, not the sources one) and select `Build Path > Add to build path`.  hyperLib should now appear under `Referenced Librariries`.  Now right click on it and select `Build Path > Configure Build Path`.  Under hyperLib, edit the source attachment.  Select `Workspace location` and browse to the `hyperlib-x.y.z-sources.jar`.

![](http://imgur.com/dqJEdAq.png)
![](http://imgur.com/CCVPkpo.png)
![](http://imgur.com/1ZmqSfY.png)
![](http://imgur.com/dSoTQzB.png)

If everything is set up right, you should be able to open classes in the jar under project explorer (under Referenced Libraries) and browse the source code of hyperLib in Eclipse.

# Write some code

At this point, you might want to try to build and deploy an empty project, just to make sure everything works.  Run your project as a `WPILib Java Deploy`.

![](http://imgur.com/CqI1Pdf.png)

Now, let's use something from hyperLib: the `HYPERRobot` class.  It is an abstract base class for a robot.  Basically, it does the stuff we always do in `teleopPeriodic()`, `autonomousPeriodic()`, `robotInit()`, etc.  It also exposes some abstract methods where you tell it what subsystems and other classes you have.  Enough talk, here's some code:

```{java}
public class Robot extends HYPERRobot {

    public static ExampleSubsystem exampleSubsystem;
    public static OI oi;

    @Override
    protected void initOI() {
        oi = new OI();
    }

    @Override
    protected void initSubsystems() {
        exampleSubsystem = new ExampleSubsystem();
        SmartDashboard.putString("Hello", "world!");
    }

    @Override
    protected void initHelpers() {
    }

    @Override
    protected void initCommands() {
    }

}
```

This should replace the contents of your `Robot` class.  It doesn't do much, but it should put the classic "Hello world" to the dashboard when it runs.  In later tutorials we'll see how to make use of the methods in this class (as well as others).