Welcome to the Autonomous wiki!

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




SampleAutoPathing.java




package org.firstinspires.ftc.teamcode.pedroPathing.autonomous;

import com.pedropathing.follower.Follower;
import com.pedropathing.geometry.BezierLine;
import com.pedropathing.geometry.Pose;
import com.pedropathing.paths.PathChain;
import com.qualcomm.robotcore.eventloop.opmode.OpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;
import com.pedropathing.util.Timer;

import org.firstinspires.ftc.teamcode.pedroPathing.Constants;

@TeleOp
public class SampleAutoPathing extends OpMode {

    private Follower follower;
    private Timer pathTimer, opModeTimer;

    public enum PathState {
        DRIVE_STARTPOS_SHOOT_POS,
        SHOOT_PRELOAD
    }

    private PathState pathState;

    // Starting positions / goals
    private final Pose startPose = new Pose(56, 8, Math.toRadians(0));
    private final Pose shootPose = new Pose(56, 20);
    //o i i a i  o i i i a i

    private PathChain driveStartPosShootPos;

    /** Build all paths once */
    public void buildPaths() {
        driveStartPosShootPos = follower.pathBuilder()
                .addPath(new BezierLine(startPose, shootPose))
                .setLinearHeadingInterpolation(startPose.getHeading(), shootPose.getHeading())
                .build();
    }

    /** Finite State Machine */
    public void statePathUpdate() {
        switch (pathState) {

            case DRIVE_STARTPOS_SHOOT_POS:
                // Start moving toward shooting position
                follower.followPath(driveStartPosShootPos, true);
                setPathState(PathState.SHOOT_PRELOAD);
                break;

            case SHOOT_PRELOAD:
                // Wait for movement to finish
                if (!follower.isBusy()) {
                    telemetry.addLine("Done State 1 (Arrived at shooting position!)");
                    // Add additional states here when needed
                }
                break;
        }
    }

    /** Change state + reset state timer */
    public void setPathState(PathState newState) {
        pathState = newState;
        pathTimer.resetTimer();
    }

    @Override
    public void init() {
        pathState = PathState.DRIVE_STARTPOS_SHOOT_POS;

        pathTimer = new Timer();
        opModeTimer = new Timer();
        opModeTimer.resetTimer();

        follower = Constants.createFollower(hardwareMap);

        buildPaths(); // IMPORTANT
    }

    @Override
    public void start() {
        opModeTimer.resetTimer();
        setPathState(pathState);
    }

    @Override
    public void loop() {
        follower.update();
        statePathUpdate();

        telemetry.addData("pathState", pathState);
        telemetry.addData("x", follower.getPose().getX());
        telemetry.addData("y", follower.getPose().getY());
        telemetry.addData("heading (deg)", Math.toDegrees(follower.getPose().getHeading()));
        telemetry.addData("path time", pathTimer.getElapsedTimeSeconds());
        telemetry.update();
    }
}
