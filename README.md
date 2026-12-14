# Tesseract workshop

Plan robot motions with Tesseract. Everything runs in Docker, and **every command on this page is run
in the `tesseract_docker` folder**. You never have to change into another folder; files in other
folders are only opened in an editor, through the links. The other repositories sit next to
`tesseract_docker`; the links to them work once they are there (step 1).

Do the [setup](#setup-both-options) once, then follow either option:

| Option | You plan with | You see the result in |
| --- | --- | --- |
| [A: RViz Tesseract Workbench](#option-a-planning-with-rviz-tesseract-workbench) | a Python client, set up in a YAML file | RViz |
| [B: Tesseract Web UI](#option-b-planning-with-tesseract-web-ui) | a page in the browser | the same page |

## Setup (both options)

### 1. Get the code

Already have the code? Open a terminal in your `tesseract_docker` folder and go to step 2.

You need:

- an X11 desktop session, and a terminal opened in it
- Docker Engine 28 or later, Compose 2.35 or later and the containerd image store
  (`docker info -f '{{.DriverStatus}}'` shows `io.containerd.snapshotter.v1`)
- `git` and `vcs` (`sudo apt install git vcstool`; with the ROS apt repository the package is
  `python3-vcstool`)

[`workshop.repos`](workshop.repos) lists the other repositories. They are placed next to
`tesseract_docker`, so clone it into an empty folder, for example `src`.

```sh
git clone -b ros2 https://github.com/akhil-gunda/tesseract_docker.git
cd tesseract_docker
vcs import .. < workshop.repos
```

### 2. Set up the terminal

In every new terminal, first go to your `tesseract_docker` folder, then:

```sh
export CURRENT_UID="$(id -u):$(id -g)"
export VIDEO_GID="$(getent group video | cut -d: -f3)"
export RENDER_GID="$(getent group render | cut -d: -f3)"
```

### 3. Build

Builds everything for both options.

```sh
docker compose --profile descriptions build simple_ur_cell_descriptions simple_ur_cell_mock \
  revised_planning_server revised_planning_client_py
```

## Option A: Planning with RViz Tesseract Workbench

### A1. Start

```sh
docker compose up -d simple_ur_cell_mock revised_planning_server \
  trajectory_conversion_service robot_rviz
```

RViz opens and shows the robot cell. Always name the services: a plain `docker compose up` would also
start the real robot driver.

### A2. Plan

```sh
docker compose run --rm revised_planning_client_py
```

The run reports `Planning succeeded`. In RViz, open the **Trajectory** tab of TesseractWorkbench.
Planning does not move the robot.

### A3. Try other examples

In your editor, open
[`config/revised_planning_client.yaml`](../revised_planning_client_py/config/revised_planning_client.yaml)
(path: `../revised_planning_client_py/config/revised_planning_client.yaml`), edit these four settings
(`task_name` is further down the file), save, and run the A2 command again. No rebuild is needed.

| `program` | `task_name` | `profiles_file` | `trajectory_name` |
| --- | --- | --- | --- |
| [`three_waypoints`](../revised_planning_client_py/revised_planning_client_py/programs/three_waypoints.py) (default) | `CartesianPipeline` | [`config/planner_profiles.yaml`](../revised_planning_client_py/config/planner_profiles.yaml) | `three_waypoints` |
| [`constraint_ee_down`](../revised_planning_client_py/revised_planning_client_py/programs/constraint_ee_down.py) | `TrajOptPipeline` | [`profiles/constraint_ee_down_profile.yaml`](../revised_planning_client_py/profiles/constraint_ee_down_profile.yaml) | `ee_down` |
| [`constraint_ee_down`](../revised_planning_client_py/revised_planning_client_py/programs/constraint_ee_down.py) | `DescartesFPipeline` | [`profiles/constraint_ee_down_profile.yaml`](../revised_planning_client_py/profiles/constraint_ee_down_profile.yaml) | `ee_down_descartes` |
| [`whiteboard_write`](../revised_planning_client_py/revised_planning_client_py/programs/whiteboard_write.py) | `CartesianPipeline` | [`config/planner_profiles.yaml`](../revised_planning_client_py/config/planner_profiles.yaml) | `whiteboard` |

Not every combination finds a solution. A failed run names the failing step, for example
`OPT_PENALTY_ITERATION_LIMIT` (the optimizer did not converge) or `Contact(s) found` (collision).
All parameters are described in [`config/README.md`](../revised_planning_client_py/config/README.md).

### A4. Execute on the mock robot (optional)

```sh
docker compose up -d trajectory_executor
docker compose run --rm revised_planning_client_py
docker compose exec trajectory_executor /usr/local/bin/entrypoint.sh \
  ros2 service call /trajectory_executor/execute std_srvs/srv/Trigger
```

The second command plans whatever the YAML file currently selects. The executor only knows plans made
while it runs. A plan starts where the robot is, so plan again after each execution.
`docker compose restart simple_ur_cell_mock` puts the robot back.

## Option B: Planning with Tesseract Web UI

### B1. Start

```sh
docker compose up -d simple_ur_cell_mock revised_planning_server \
  trajectory_conversion_service kinematics_service planning_web
```

Coming from option A, the same command only adds what is not running yet. Always name the services: a
plain `docker compose up` would also start the real robot driver.

### B2. Plan

Open <http://localhost:8080>. The robot appears after a few seconds. Then:

1. Under **Open a program (.py)**, choose a **Program file** and press **Open**. If a notice says
   *Not opened yet*, press **Open** again.
2. Under **Robot and planner**, set **Pipeline** for that program:

   | Program file | Pipeline |
   | --- | --- |
   | `three_waypoints` | `CartesianPipeline` |
   | `constraint_ee_down` | `TrajOptPipeline` or `DescartesFPipeline` |
   | `whiteboard_write` | `CartesianPipeline` |

3. Press **Plan**, then **▶ Play**.

Leave **Profiles file** and **Program profile** as **Open** sets them. The
[UI guide](../revised_planning_client_py/docs/UI_GUIDE.md) is a tour of the page.

- What you save in the page is written into your
  [`revised_planning_client_py`](../revised_planning_client_py/) folder.
- The page has no login and listens on all network interfaces.

### B3. Execute on the mock robot (optional)

The page does not execute plans. To move the mock robot, run the start
command of [A1](#a1-start) (it adds RViz, which the Python client needs), then step
[A4](#a4-execute-on-the-mock-robot-optional). That runs the plan of the Python client (the YAML file),
not the one on the page.

## Stop

```sh
docker compose down
```

## What runs

| Service | Comes from | What it does |
| --- | --- | --- |
| `simple_ur_cell_mock` | [`simple_ur_cell`](../simple_ur_cell/) | Mock UR5e robot |
| `revised_planning_server` | [`revised_planning_server`](../revised_planning_server/) | Plans motions |
| `trajectory_conversion_service` | [`revised_planning_server`](../revised_planning_server/) | Converts plans for RViz (package `tesseract_planning_conversions`) |
| `robot_rviz` | [`revised_planning_server`](../revised_planning_server/) | RViz with the TesseractWorkbench panel |
| `revised_planning_client_py` | [`revised_planning_client_py`](../revised_planning_client_py/) | Sends one planning request |
| `kinematics_service` | [`revised_planning_server`](../revised_planning_server/) | FK, IK and collision checks for the web page |
| `planning_web` | [`revised_planning_client_py`](../revised_planning_client_py/) | Web UI on <http://localhost:8080> |
| `trajectory_executor` | [`revised_planning_client_py`](../revised_planning_client_py/) | Runs the last plan on the robot |

[`compose.yaml`](compose.yaml) includes the compose file of each repository:
[server](../revised_planning_server/docker/compose.yaml), [client and web UI](../revised_planning_client_py/docker/compose.yaml),
[robot](../simple_ur_cell/docker/docker-compose.yml). Settings shared by all of them are in [`.env`](.env).
The ROS packages are built inside the images; you do not build them yourself.

## If something does not work

| Symptom | Fix |
| --- | --- |
| The client times out waiting for `/joint_states` | Add `--force-recreate` to the start command (A1 or B1). Do the same after a network change. If your shell sets `RMW_IMPLEMENTATION` or `ROS_DOMAIN_ID`, unset them: they override [`.env`](.env). |
| The RViz window does not open | `docker compose restart robot_rviz`, then `docker compose logs robot_rviz`. |

The containers use `ROS_DOMAIN_ID=0` and the host network, so use a network of your own.
