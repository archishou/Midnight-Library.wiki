MasqLinearOpMode

The MasqLinearOpMode implement the MasqRobot, and DashBoard so its not necessary to create a new MasqRobot and new  DashBoard for every opMode 
Example Implementation 


@Autonomous(name = "AutoTest", group = "Test")
public class AutoTest extends MasqLinearOpMode {

    public void runLinearOpMode() throws InterruptedException {
        while (!isStarted()) {
            dashBoard.create("Status", "Initialized");
            dashBoard.create(robot.driveTrain);
            dashBoard.create(robot.imu);
            dashBoard.update();
        }

        waitForStart();
        robot.drive(90, Direction.FORWARD);
        robot.turn(90, Direction.FORWARD);

    }
}