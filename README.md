# 26 임베디드시스템 10조 TurtleBot3 Burger

ROS 2 Jazzy, WSL2 Ubuntu 24.04, TurtleBot3 Burger, Gazebo Harmonic

## 설치
ROS 2 Jazzy(`ros-jazzy-desktop`)를 먼저 설치하고, 그다음 TurtleBot3 패키지를 설치한다.
```bash
sudo apt install -y ros-jazzy-turtlebot3 ros-jazzy-turtlebot3-msgs ros-jazzy-ros-gz ros-jazzy-turtlebot3-gazebo ros-jazzy-turtlebot3-cartographer ros-jazzy-turtlebot3-navigation2
```
레포를 받아 빌드한다.
```bash
git clone https://github.com/gustjr3332/26_Embedded_Sys_Team_10.git ~/tb3 && cd ~/tb3
source scripts/env.sh
colcon build && source install/setup.bash
```

## SLAM과 Nav2
터미널마다 `source scripts/env.sh`를 먼저 실행한다. 실물 로봇이면 `use_sim_time:=False`를 붙인다.
```bash
ros2 launch tb3_team10 sim.launch.py     # 1) 시뮬레이션
ros2 launch tb3_team10 slam.launch.py    # 2) SLAM (텔레옵 `ros2 run turtlebot3_teleop teleop_keyboard`로 지도 작성)
ros2 run nav2_map_server map_saver_cli -f ~/map   # 3) 지도 저장
ros2 launch tb3_team10 nav.launch.py     # 4) Nav2 (기본 지도: 패키지의 maps/map.yaml)
ros2 launch tb3_team10 nav.launch.py map:=$HOME/map.yaml   # 내 지도로 실행
```
SLAM과 Nav2는 동시에 켜지 않는다. 팀 지도는 `src/tb3_team10/maps/`에 넣는다.
- 진행 상황·설치 체크리스트: [docs/SETUP.md](docs/SETUP.md)
- 지도: `src/tb3_team10/maps/`
- AI 에이전트 규칙: [docs/AI_AGENT_RULES.md](docs/AI_AGENT_RULES.md)
## wander로 SLAM 자율 매핑
`scripts/wander.py`가 라이다만 보고 장애물을 피하며 돌아다니는 동안 Cartographer가 지도를 그린다. 키보드로 조종할 필요가 없다. 실습장 지도(`src/tb3_team10/maps/lab.*`)도 이 방법으로 만들었다.

새 터미널을 열 때마다 `cd ~/tb3 && source scripts/env.sh`부터 실행한다. 시뮬과 실물은 아래 표의 명령만 다르다.

| 터미널 | 시뮬레이션 | 실물 로봇 |
|---|---|---|
| 1. 로봇 | `LIBGL_ALWAYS_SOFTWARE=1 GZ_IP=127.0.0.1 ros2 launch tb3_team10 sim.launch.py` | SBC에 SSH 접속 후 `ros2 launch turtlebot3_bringup robot.launch.py` |
| 2. SLAM (RViz가 같이 뜬다) | `ros2 launch tb3_team10 slam.launch.py` | `ros2 launch tb3_team10 slam.launch.py use_sim_time:=False` |
| 3. 자율 매핑 (300초) | `python3 scripts/wander.py 300 --ros-args -p use_sim_time:=true` | `python3 scripts/wander.py 300` |

- 시뮬의 두 환경변수는 WSL2에서 Gazebo GUI가 segfault로 죽는 문제를 피하려고 넣었다. 일반 Ubuntu에서는 빼도 된다.
- wander는 전방 0.40m 안에 물체가 있으면 넓은 쪽으로 돌고, 옆이 0.25m 안이면 비켜 간다. 정한 시간이 지나거나 Ctrl+C를 누르면 정지 명령을 보내고 끝난다. 스캔이 0.5초 넘게 끊겨도 멈춘다.
- 실물은 바닥에서만 돌린다. 라이다는 책상 끝 낭떠러지를 보지 못한다. 그래도 로봇이 계속 움직이면 `ros2 topic pub --once /cmd_vel geometry_msgs/msg/TwistStamped "{}"`로 세운다.
- 구석이 덜 그려졌으면 wander를 한 번 더 돌리거나 텔레옵(`ros2 run turtlebot3_teleop teleop_keyboard`)으로 채운다. 둘을 동시에 켜지 않는다.

RViz에서 벽이 빈틈없이 이어지면 터미널 3에서 지도를 저장한다. SLAM(터미널 2)은 저장이 끝날 때까지 켜 둔다. `~/map.pgm`과 `~/map.yaml`이 생긴다.
```bash
ros2 run nav2_map_server map_saver_cli -f ~/map
```
팀에서 같이 쓸 지도는 `src/tb3_team10/maps/`에 복사한다.

## Nav2 자율주행
wander와 SLAM을 끈 뒤 터미널 2에서 실행한다. 실물은 `use_sim_time:=False`를 붙인다.
```bash
ros2 launch tb3_team10 nav.launch.py                        # 패키지의 maps/map.yaml 사용
ros2 launch tb3_team10 nav.launch.py map:=$HOME/map.yaml    # 직접 만든 지도 사용
```
RViz에서 2D Pose Estimate로 초기 위치를 찍고 Nav2 Goal로 목표를 찍는다. Nav2가 도는 동안 wander와 텔레옵은 끈다. 셋이 모두 `/cmd_vel`에 명령을 보내기 때문이다.

## 문서
- 진행 상황과 설치 체크리스트: [docs/SETUP.md](docs/SETUP.md)

## 협업 규칙
- `main`에 직접 push하지 않는다. `feat/이름-내용` 브랜치를 만들어 PR을 올리고, 상대가 승인하면 merge한다.
- 강의 PDF, 비밀번호, Wi-Fi 정보는 올리지 않는다(public 레포).
