# AIRLab Ground Robots

## To use inside a Docker container

### Build the docker image

```bash
./bin/image_build.sh
```

### Run the container

```bash
./bin/run_container.sh
```

### Start a new shell inside the container

```bash
./bin/shell_container.sh
```

## Building
Run inside the container:

```bash
cd test_ws
colcon build
```

## Checklist

- Connect to AIRLAB network with the machine you are planning to run the ros2 nodes
- Match the ip of the machine running ros2 nodes with the config inside [optitrack config](./test_ws/src/mocap4ros2_optitrack/mocap4r2_optitrack_driver/config/mocap4r2_optitrack_driver_params.yaml)
- Match the ip of the optitrack machine with the config inside [optitrack config](./test_ws/src/mocap4ros2_optitrack/mocap4r2_optitrack_driver/config/mocap4r2_optitrack_driver_params.yaml)
- Config file [mocap tf2 config](./test_ws/src/mocap4r2_tf2/config/tf2_params.yaml) contains a map from rigid body ids to robot names. List all robots you are planning to use and match the names and ids with the rigid bodies defined on the optitrack machine (the name of the app is Motive, ask for help with motion capture)
- To connect to a robot `sub<id>`, turn on the robot and run the following on your ros2 machine:
```
ssh sub<id>@192.168.0.<id>
```
- Each robot comes with `alp_setup.sh` that you can run once you connect for some initial setup. Look inside `alp_setup.sh` to see if you need some other setup for your use.
- Make sure to match the `ROS_DOMAIN_ID` on your ros2 machine and the robots by running `export ROS_DOMAIN_ID=<your-choice-of-id>` on every shell (or set them once in your shell configuration).

## Running basics

- Depending on whether you are running multiple robots or a single one run one of the following commands on the robot's shell (exact names might be slightly different):
```
ros2 run four_motor_controller motor_controller
```
```
ros2 run four_motor_controller motor_controller_multi_robot
```
- Running the motor controllers on ros2 machine (see [`motor_controller.py`](./test_ws/src/motor_controller/motor_controller/motor_controller.py) for details):
```
ros2 launch motor_controller motor_controller_launch.py
```
- Launching the optitrack node:
```
ros2 launch mocap4r2_optitrack_driver optitrack2.launch.py
```
- Launching the node for mocap tf2:
```
ros2 launch mocap4r2_tf2 mocap4r2_tf2.launch.py
```
- Launching the node for car pid controller (see [`car_pid_controler.py`](./test_ws/src/car_pid_controller/car_pid_controller/car_pid_controller.py) for details):
```
ros2 run car_pid_controller car_pid_controller.py
```

At this point, you should be able to publish to the `/target` topic to get the robot moving. Your higher level planner could publish to this topic as well.

Instead of the pid controller, you can use a controller of your own too. Your controller needs to publish to `<robot_namespace>/speed_command` (or `speed_command` if using single robot) so that the motor controller can compute and publish the corresponding motor signals.

## Robots and IP addresses (subject to change)

- sub1:192.168.0.101; 521 
- sub5:192.168.0.5; 525
- sub7:192.168.0.7; 527
- sub8:192.168.0.8; 528
- sub3:192.168.0.33; 523 # Tank
- sub4:192.168.0.14; 524 # Tank
- sub00:192.168.0.10; 500 #obstacle
- sub5:192.168.0.55; 555 #obstacle pin sub5sub5

## Open Issues

- [ ] OpenCV is not needed for the code in this repo and its installation is removed from the [Dockerfile](./Dockerfile). There may be redundant building stages that could be removed.
- [ ] The launch file for `car_pid_controller` and the config parsing seems broken. We hardcoded several parameters of the pid into its source file as a fast workaround.
