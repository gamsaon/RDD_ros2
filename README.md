# RDD_ros2

차체와 센서 모델을 ROS 2 Humble 환경에서 보려고 만든 RDD 시뮬레이션 자료입니다. `rdd_description`은 로봇 모델, `rdd_gazebo`는 가상 환경, `rdd_navigation`은 주행 설정입니다. 모델 파일을 받으려면 Git LFS가 필요합니다.

저희가 제작한 실물 기체와 당시 로봇 PC에서 쓴 ROS Noetic 환경은 [rdd_robot](https://github.com/gamsaon/rdd_robot)에서 확인할 수 있습니다. 아래 실행 순서는 Gazebo용입니다.

## 처음 준비하기

ROS와 `package.xml`에 선언된 의존성, colcon, **Git LFS**가 필요합니다.
메시 27개(`.dae`, `.stl`, 총 약 580 MB)를 Git LFS로 관리하므로 소스를 받은 뒤
실제 모델 파일도 내려받아야 합니다.

```bash
cd ~/ros2_ws/src/RDD_ros2
git lfs install --local
git lfs pull
git lfs fsck

cd ~/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --symlink-install --packages-up-to rdd_description rdd_gazebo rdd_navigation
source install/setup.bash
```

`git lfs` 명령이 없으면 먼저 `sudo apt install git-lfs`로 설치합니다.
`git lfs ls-files`의 파일 앞에 `*`가 있으면 실제 파일이고, `-`는 포인터 상태입니다.
작은 텍스트 파일에 `version https://git-lfs.github.com/spec/v1`만 들어 있다면
모델 다운로드가 아직 끝나지 않은 것입니다.

## 모델 확인

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export ROS_DOMAIN_ID=179
ros2 launch rdd_description display.launch.py
```

RViz와 관절 슬라이더를 여는 모델 표시용 명령입니다. Gazebo 실행과는 별도
터미널·작업으로 사용합니다.

## Gazebo 시뮬레이션

```bash
source /usr/share/gazebo/setup.sh
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export ROS_DOMAIN_ID=179
export GAZEBO_MASTER_URI=http://127.0.0.1:11479
export GAZEBO_MODEL_DATABASE_URI=
ros2 launch rdd_description gazebo.launch.py gui:=false
```

`gui:=false`는 Gazebo 창을 열지 않습니다. 카메라 센서는 그래픽 렌더링을
사용하므로 로그인한 그래픽 세션의 `DISPLAY`, `XAUTHORITY`가 필요할 수 있습니다.
소프트웨어 렌더링은 같은 터미널에서 `export LIBGL_ALWAYS_SOFTWARE=1`로 선택합니다.
Gazebo 창도 보려면 `gui:=true`를 사용합니다. 종료는 실행한 터미널에서 `Ctrl+C`입니다.

Gazebo 기본 환경을 먼저 불러와 설치된 `sun` 등 모델과 리소스 경로를 포함합니다.
위 명령은 설치된 리소스를 사용하고 모델 서버에서 추가 자료를 받지 않습니다.
실제 CAD 메시가 크므로 첫 시작에는 시간이 걸릴 수 있습니다.

다른 터미널에서 같은 Humble 환경과 도메인을 설정한 후 상태를 확인합니다.

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
export ROS_LOCALHOST_ONLY=1
export ROS_DOMAIN_ID=179
ros2 topic echo /clock --once
ros2 topic echo /scan --once --qos-reliability best_effort
ros2 control list_controllers
```

주행, 조인트 상태, 리니어·적재·캐스터 컨트롤러가 Gazebo 내부에서 실행됩니다.
USB 릴레이나 실물 장치용 노드는 이 실행에 포함되지 않습니다.

## 새 노트북 실행 문제 수정과 검증

2026-09-12에 새 Humble 환경에서 빌드한 결과, `--symlink-install`로 설치한
Python 노드 6개의 원본 실행 비트가 없어 `executable not found`가 발생했습니다.
`CMakeLists.txt`의 `install(PROGRAMS ...)` 대상에 실행 비트를 기록했습니다.

Git LFS 없이 받은 DAE 포인터를 Gazebo가 Collada 메시로 해석하면
`ColladaLoader -> TiXmlElement::Attribute`에서 충돌하는 것도 GDB로 확인했습니다.
이 경우 모델 형상이나 물리 설정을 바꾸지 않고 `git lfs pull`로 원본을 받습니다.

실제 모델 다운로드 후 새 Humble 환경에서 확인한 결과:

- Git LFS 27개 원본 다운로드와 `git lfs fsck` 통과, 남은 포인터 0개.
- `gui:=false`, 로컬 전용 ROS 도메인 179에서 모델 생성 성공.
- `/clock` 72개 수신, 시뮬레이션 시간 0.1초에서 7.2초까지 진행.
- `/scan` 104개 수신. 마지막 스캔의 720개 거리가 모두 유효 범위 내.
- `joint_state_broadcaster`, `diff_drive_base_controller`,
  `linear_position_controller`, `load_position_controller`,
  `caster_position_controller` 모두 `active` 확인.
- 검증으로 시작한 프로세스는 모두 종료했고 남은 프로세스는 없었습니다.

종료 시에는 아직 개선할 부분이 있습니다. `Ctrl+C` 처리에서 적재·캐스터
동기화 노드가 중복 `rclpy.shutdown()` 예외를 출력했고, Gazebo 서버는 launch의
SIGTERM/SIGKILL 단계까지 필요했습니다. 정상 실행 중의 메시 충돌은 해결됐지만
종료가 항상 매끄럽다고 보장하지 않습니다. GUI 조작과 SLAM/Nav2 경로 주행은
이번 검사에서 검증하지 않았습니다.
