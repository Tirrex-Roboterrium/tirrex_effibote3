# tirrex_effibote3

Effibot E3 demonstration using the current `tirrex_core` launch and meta-description format.

```bash
ros2 launch tirrex_effibote3 effibote3.launch.py mode:=simulation_gazebo
```

The base uses the `effidence/effibote3` configuration. The joystick, Drotek F9P GPS
and Xsens MTi IMU are enabled; the LMS151 lidar remains disabled in `devices.yaml`.
Sensor positions, connection settings and the `MAGC` NTRIP mountpoint are retained.
The F9P is configured as a single-antenna receiver.

`simulation.yaml` selects the world for Gazebo or Gazebo Classic and places the
`effibote3` entity at the world origin. `localisation.yaml` contains the Kalman
filter parameters; localisation plugins are included by the base and sensor profiles.
