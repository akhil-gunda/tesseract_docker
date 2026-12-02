# Tesseract workshop

Plan robot motions with Tesseract and look at them in RViz. Everything runs in Docker, and **every
command on this page is run in this folder** (`tesseract_docker`).

## What runs

| Service | Comes from | What it does |
| --- | --- | --- |
| `simple_ur_cell_mock` | `simple_ur_cell` | Mock UR5e robot |
| `revised_planning_server` | `revised_planning_server` | Plans motions |
| `trajectory_conversion_service` | `revised_planning_server` | Converts plans for RViz (package `tesseract_planning_conversions`) |
| `robot_rviz` | `revised_planning_server` | RViz with the TesseractWorkbench panel |
| `revised_planning_client_py` | `revised_planning_client_py` | Sends one planning request |
| `trajectory_executor` | this repository | Runs the last plan on the robot |

`compose.yaml` includes the compose file of each repository, so you do not change folders.
The ROS packages are built inside the images; you do not build them yourself.

## 1. Get the code

You need Docker with Compose, `vcs` (`sudo apt install python3-vcstool`) and an X11 desktop session.

```sh
git clone -b ros2 https://github.com/akhil-gunda/tesseract_docker.git
cd tesseract_docker
vcs import workspace/src < workshop.repos
```

## 2. Set up the terminal

In every new terminal:

```sh
export CURRENT_UID="$(id -u):$(id -g)"
export VIDEO_GID="$(getent group video | cut -d: -f3)"
export RENDER_GID="$(getent group render | cut -d: -f3)"
```

## 3. Build

```sh
docker compose --profile descriptions build simple_ur_cell_descriptions simple_ur_cell_mock \
  revised_planning_server revised_planning_client_py
```

## 4. Start

```sh
docker compose up -d simple_ur_cell_mock revised_planning_server \
  trajectory_conversion_service robot_rviz
```

RViz opens and shows the robot cell. Always name the services: a plain `docker compose up` would also
start the real robot driver.

## 5. Plan

```sh
docker compose run --rm revised_planning_client_py
```

The run ends with `Planning succeeded`. In RViz, open the **Trajectory** tab of TesseractWorkbench.
Planning does not move the robot.

To try other programs and pipelines, see
[Try other examples](workspace/src/planning_playground/revised_planning_client_py/README.md#try-other-examples)
in the client's README.

## 6. Execute (optional)

```sh
docker compose up -d trajectory_executor
docker compose run --rm revised_planning_client_py
docker compose exec trajectory_executor /usr/local/bin/entrypoint.sh \
  ros2 service call /trajectory_executor/execute std_srvs/srv/Trigger
```

The executor only knows plans made while it runs. A plan starts where the robot is, so plan again
after each execution. `docker compose restart simple_ur_cell_mock` puts the robot back.

## 7. Stop

```sh
docker compose down
```

## If something does not work

| Symptom | Fix |
| --- | --- |
| The client times out waiting for `/joint_states` | Add `--force-recreate` to the command of step 4. Do the same after a network change. |
| The RViz window does not open | `docker compose restart robot_rviz`, then `docker compose logs robot_rviz`. |

The containers use `ROS_DOMAIN_ID=0` and the host network, so use a network of your own.

## Next: the web UI

Plan in the browser with the `feature/ui-web-prototype` branch. Stop the containers, then switch
this repository, the server and the client to that branch. `simple_ur_cell` stays on `ros2`.

```sh
docker compose down
# Undo your edits from the examples, or the switch is refused.
git -C workspace/src/planning_playground/revised_planning_client_py restore config
git switch feature/ui-web-prototype
git -C workspace/src/planning_playground/revised_planning_server switch feature/ui-web-prototype
git -C workspace/src/planning_playground/revised_planning_client_py switch feature/ui-web-prototype
```

Now open `README.md` in this folder again: after the switch it is the web UI README. Start at step 2.

## Development shells (not needed for the workshop)

`tesseract_ros2_shell`, `tesseract_ros2_moveit` and `workspace_builder` are defined in
`compose.run.yaml` and `compose.build.yaml`. `example_UR.repos` imports the wider playground.
