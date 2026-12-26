# Tactile-Estimator-Controller (ICRA 2023)

Estimates where a grasped object touches its surroundings, and the contact force, from two GelSlim tactile sensors.
A small network turns tactile images into a relative displacement; a GTSAM factor graph (ISAM2) with custom factors
estimates contact point or line, wrench and grasp stiffness, and plans the next motion.

- `codes/tactile_module.py`, `networkmodels.py`: tactile network, weights in `weights/cnn_fc/`
- `codes/utils_gtsam.py`: factor graph, detection of contact changes (point -> line -> patch)
- `codes/replay.py`: replay of the bundled recording; `codes/run.py`, `packing_environment.py`: real robot (ROS, ABB arm)
- `custom-factors/v2`: C++ factors with Python wrapper; `sample_data/`: one recording, 504 steps, with online estimates

## Docker

    docker build -t osrr/sangwkim__tactile-estimator-controller:demo .
    docker run --rm --init osrr/sangwkim__tactile-estimator-controller:demo            # CPU, 3 min, compares with the recording
    docker run --rm --init --gpus all osrr/sangwkim__tactile-estimator-controller:demo /opt/demo/run_replay_xvfb.sh

`docker/demo/replay_headless.py` runs the authors' classes in the loop of `replay.py` without drawing and saves every
estimate; `evaluate.py` compares them with the recording. The second command runs the unmodified `replay.py` on a
virtual display (figures in `/opt/plots`). GTSAM is built at commit 69a3a75; Python 3.8, PyTorch 1.8.1.

`docker/demo/detector_test.py`: extra test of the two contact changes. The recording changed to line mode at record 314 (not 361, which our criterion uses), and the robot program stops at the patch contact, before the step where the replay reports a graph error.
