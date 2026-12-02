# Tesseract workshop

Plan robot motions with Tesseract: with a Python client and RViz, or in the browser. Everything runs
in Docker, and **every command on this page is run in the `tesseract_docker` folder**. You never have
to change into another folder; files in other folders are only opened in an editor, through the links.
The links into `workspace/` work once the code is there (step 1).

## 1. Get the code

Already have the code? Open a terminal in your `tesseract_docker` folder and go to step 2.

You need Docker with Compose, `vcs` (`sudo apt install python3-vcstool`) and an X11 desktop session.
[`workshop.repos`](workshop.repos) lists the other repositories.

```sh
git clone -b ros2 https://github.com/akhil-gunda/tesseract_docker.git
cd tesseract_docker
vcs import workspace/src < workshop.repos
```

## 2. Set up the terminal

In every new terminal, first go to your `tesseract_docker` folder, then:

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

### Try other examples

Stay in `tesseract_docker` in the terminal. In your editor, open
[`config/revised_planning_client.yaml`](workspace/src/planning_playground/revised_planning_client_py/config/revised_planning_client.yaml)
(path: `workspace/src/planning_playground/revised_planning_client_py/config/revised_planning_client.yaml`), edit these four lines, save, and run the command
above again. No rebuild is needed.

| `program` | `task_name` | `profiles_file` | `trajectory_name` |
| --- | --- | --- | --- |
| [`three_waypoints`](workspace/src/planning_playground/revised_planning_client_py/revised_planning_client_py/programs/three_waypoints.py) (default) | `CartesianPipeline` | [`config/planner_profiles.yaml`](workspace/src/planning_playground/revised_planning_client_py/config/planner_profiles.yaml) | `three_waypoints` |
| [`constraint_ee_down`](workspace/src/planning_playground/revised_planning_client_py/revised_planning_client_py/programs/constraint_ee_down.py) | `TrajOptPipeline` | [`profiles/constraint_ee_down_profile.yaml`](workspace/src/planning_playground/revised_planning_client_py/profiles/constraint_ee_down_profile.yaml) | `ee_down` |
| [`constraint_ee_down`](workspace/src/planning_playground/revised_planning_client_py/revised_planning_client_py/programs/constraint_ee_down.py) | `DescartesFPipeline` | [`profiles/constraint_ee_down_profile.yaml`](workspace/src/planning_playground/revised_planning_client_py/profiles/constraint_ee_down_profile.yaml) | `ee_down_descartes` |
| [`whiteboard_write`](workspace/src/planning_playground/revised_planning_client_py/revised_planning_client_py/programs/whiteboard_write.py) | `CartesianPipeline` | [`config/planner_profiles.yaml`](workspace/src/planning_playground/revised_planning_client_py/config/planner_profiles.yaml) | `whiteboard` |

Not every combination finds a solution. A failed run names the failing step, for example
`OPT_PENALTY_ITERATION_LIMIT` (the optimizer did not converge) or `Contact(s) found` (collision).
All parameters are described in [`config/README.md`](workspace/src/planning_playground/revised_planning_client_py/config/README.md).

## 6. Execute (optional)

```sh
docker compose up -d trajectory_executor
docker compose run --rm revised_planning_client_py
docker compose exec trajectory_executor /usr/local/bin/entrypoint.sh \
  ros2 service call /trajectory_executor/execute std_srvs/srv/Trigger
```

The executor only knows plans made while it runs. A plan starts where the robot is, so plan again
after each execution. `docker compose restart simple_ur_cell_mock` puts the robot back.

## 7. Plan in the browser (web UI)

The images from step 3 already contain it, and the services from step 4 keep running. Start two more:

```sh
docker compose up -d kinematics_service planning_web
```

Open <http://localhost:8080>. The robot appears after a few seconds. Choose a program, press
**Open**, then **Plan**. The
[UI guide](workspace/src/planning_playground/revised_planning_client_py/docs/UI_GUIDE.md) is a tour
of the page.

- What you save in the page is written into your
  [`revised_planning_client_py`](workspace/src/planning_playground/revised_planning_client_py/) folder.
- The **Execute** panel does not work yet; use step 6 to move the mock robot.
- The page has no login and listens on all network interfaces.

## 8. Stop

```sh
docker compose down
```

## What runs

| Service | Comes from | What it does |
| --- | --- | --- |
| `simple_ur_cell_mock` | [`simple_ur_cell`](workspace/src/descriptions/simple_ur_cell/) | Mock UR5e robot |
| `revised_planning_server` | [`revised_planning_server`](workspace/src/planning_playground/revised_planning_server/) | Plans motions |
| `trajectory_conversion_service` | [`revised_planning_server`](workspace/src/planning_playground/revised_planning_server/) | Converts plans for RViz (package `tesseract_planning_conversions`) |
| `robot_rviz` | [`revised_planning_server`](workspace/src/planning_playground/revised_planning_server/) | RViz with the TesseractWorkbench panel |
| `revised_planning_client_py` | [`revised_planning_client_py`](workspace/src/planning_playground/revised_planning_client_py/) | Sends one planning request |
| `kinematics_service` | [`revised_planning_server`](workspace/src/planning_playground/revised_planning_server/) | FK, IK and collision checks for the web page |
| `planning_web` | [`revised_planning_client_py`](workspace/src/planning_playground/revised_planning_client_py/) | Web UI on <http://localhost:8080> |
| `trajectory_executor` | [this repository](compose.run.yaml) | Runs the last plan on the robot |

[`compose.yaml`](compose.yaml) includes the compose file of each repository:
[server](workspace/src/planning_playground/revised_planning_server/docker/compose.yaml), [client and web UI](workspace/src/planning_playground/revised_planning_client_py/docker/compose.yaml),
[robot](workspace/src/descriptions/simple_ur_cell/docker/docker-compose.yml) and this repository's [`compose.run.yaml`](compose.run.yaml) and
[`compose.build.yaml`](compose.build.yaml). Settings shared by all of them are in [`.env`](.env).
The ROS packages are built inside the images; you do not build them yourself.

## If something does not work

| Symptom | Fix |
| --- | --- |
| The client times out waiting for `/joint_states` | Add `--force-recreate` to the command of step 4. Do the same after a network change. |
| The RViz window does not open | `docker compose restart robot_rviz`, then `docker compose logs robot_rviz`. |

The containers use `ROS_DOMAIN_ID=0` and the host network, so use a network of your own.

## Development shells (not needed for the workshop)

`tesseract_ros2_shell`, `tesseract_ros2_moveit` and `workspace_builder` are defined in
[`compose.run.yaml`](compose.run.yaml) and [`compose.build.yaml`](compose.build.yaml).
[`example_UR.repos`](example_UR.repos) imports the wider playground.
