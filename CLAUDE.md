# CLAUDE.md

## What this is

tams_tactile_sensor_array (TAMS group, University of Hamburg; maintainer Niklas Fiedler): the ROS 1 (catkin,
Python 3) driver for the modular tactile sensor arrays of Fiedler, Ruppel, Jonetzko, Hendrich, Zhang, "A Low-Cost
Modular System of Customizable, Versatile, and Flexible Tactile Sensor Arrays", IROS 2021
(DOI 10.1109/IROS51168.2021.9635851; the paper is not named in the repository, identified via dblp). The
hardware (sensor PCBs, microcontroller firmware) is not in this repository; only the host-side reader,
visualizers and the evaluation scripts are.

## Layout

- `src/tams_tactile_sensor_array/tactile_sensor_array.py` - ROS node `TactileSensorArray`: opens a serial port
  (pyserial) or a Bluetooth RFCOMM socket (pybluez), reads frames `[sensor id byte][w*h 10-bit values, MSB first,
  padded to ceil(1.25*w*h) bytes][0x00]` (decoded with `bitstring`), publishes
  `TactileSensorArrayData` on `<sensor_data_namespace>/<id>`. Before the first frame it skips to the next 0x00;
  unknown ids are skipped the same way.
- `src/.../tactile_sensor_array_standalone.py` - the same reader without ROS (dict config, callback).
- `msg/TactileSensorArrayData.msg` - header, sensor_id, width, height, `int32[] data`.
- `config/params.yaml` (3 sensors 6x6, Bluetooth), `config/params_diana.yaml` (2 sensors, `/dev/ttyUSB0`).
- `launch/tactile_sensor.launch`, `launch/tactile_sensor_diana.launch` (driver + optional visualizers).
- `scripts/tactile_visualizer.py` (OpenCV `imshow` heat map; needs a display),
  `scripts/visualize_markers.py` (RViz `MarkerArray` on `robotiq/tactile_data` for sensors 1-3, Robotiq
  3-finger gripper frames).
- `scripts/evaluation/` - rosbag analysis of the calibration experiment (`/tactile_sensor_data/1` vs
  `/wireless_ft/wrench_3`): `most_used_taxel.py`, `extract_csv.py` (force/value CSV for one taxel),
  `force_value_plot.py` (scatter + box plot, `plt.show()`).
- Readings are high when unloaded; load = 1024 - value.

## Build / run (upstream, no instructions in the repo)

```bash
cd ~/catkin_ws/src && git clone https://github.com/TAMS-Group/tams_tactile_sensor_array
cd .. && catkin_make && source devel/setup.bash
roslaunch tams_tactile_sensor_array tactile_sensor_diana.launch     # needs the sensor on /dev/ttyUSB0
```

## Docker (replication)

- `Dockerfile` - `ros:noetic-ros-base-focal`, apt `python3-serial python3-bluez python3-bitstring`, cv_bridge,
  matplotlib, Xvfb, `python-is-python3` (the visualizers use `#!/usr/bin/env python`); `catkin_make -j3` in
  `/ws`; non-root user `demo`; CMD `docker/demo/run_demo.sh`.
- `docker/demo/tactile_protocol.py` - packs synthetic frames in the driver's wire format (Gaussian pressure blob
  per sensor, hotspot taxel 14/21/8, force 0.5-9.5 N sine).
- `docker/demo/fake_sensor_board.py` - ROS node emulating the main controller on a pty (`$DEMO_OUT/ttyTACTILE`),
  plus a matching `/wireless_ft/wrench_3`; writes one unknown-id frame that the driver must skip.
- `docker/demo/demo.launch` - driver with upstream `params.yaml` switched to serial on the pty,
  `visualize_markers.py`, `tactile_visualizer.py 1` (under Xvfb).
- `docker/demo/check_driver.py` - every decoded message must equal a sent frame bit-exactly, headers/sizes right,
  MarkerArray 3x36 cubes. `docker/demo/check_standalone.py` - same for the ROS-free reader.
- `docker/demo/correlate_csv.py` - Pearson r of force vs load in the `extract_csv.py` output.
- `docker/demo/run_demo.sh` - runs all of it and prints `[demo] RESULT: PASS|FAIL`. Env: `DEMO_FRAMES` [200],
  `DEMO_RATE` [50], `DEMO_TIMEOUT` [120], `DEMO_OUT` [mktemp -d].

```bash
docker build -t osrr/tams-group__tams_tactile_sensor_array:demo .
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void osrr/tams-group__tams_tactile_sensor_array:demo
```
