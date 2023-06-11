This is a basic tutorial meant for creating a basic frc robot project using this repository.

### File Structure

`src/main/java/frc/robot`

---- `Main.java`

---- `Robot.java`

---- `robots`

---- ---- `ExampleContainer.java`

---- `commands`

---- ---- `ExampleAuto.java`

Main.java contains the simple main() function which launches the Robot class. From there, the Robot class loads a RobotContainer using the `RobotChooser`. Stuff like the SendableChooser for the autonomous routines should be in Robot.java. ExampleContainer.java should contain all of the subsystems. autonomous routines and other commands should be located in example auto.