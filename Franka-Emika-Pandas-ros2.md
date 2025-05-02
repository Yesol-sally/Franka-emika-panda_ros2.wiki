아래의 코드를 그대로 실행한 과정이다.
https://github.com/frankaemika/franka_ros2/blob/humble/README.md

**Also install the Development Tools package:**

```
sudo apt install ros-dev-tools
```
Installing the Desktop or Bare Bones should automatically source the ROS2 environment but, under some circumstances you may need to do this again:

```
source /opt/ros/humble/setup.sh
```
**Create a ROS 2 Workspace:**

```
mkdir -p ~/franka_ros2_ws/src
cd ~/franka_ros2_ws  # not into src
```
**Clone the Repositories:**
```
 git clone https://github.com/frankaemika/franka_ros2.git src
```
**Install the dependencies**
```
vcs import src < src/franka.repos --recursive --skip-existing
```
**Detect and install project dependencies**
```
rosdep install --from-paths src --ignore-src --rosdistro humble -y
```
여기서 디펜던시를 확인하는 경우 오류가 생겼다....
```
rosdep install -i --from-path src --rosdistro humble -y
```
만약 위 코드 실행 시 아래의 오류가 뜨면,
```
ERROR: the following packages/stacks could not have their rosdep keys resolved
to system dependencies:
turtlesim: Cannot locate rosdep definition for [qtbase5-dev]
```
아래의 코드를 쓰면 해결된다(출처: https://github.com/CDSL-UoS/Study_ROS2_2024-1/blob/main/add01-How-to-make-ROS2-Workspace.md)
```
sudo rosdep init
rosdep update
```
내 문제의 경우 이전 에러코드의 지침에 따라 `rosdep install -i --from-path src --rosdistro humble -y`
를 실행하면 아래와 같은 에러가 떴는데,
```
rosdep install -i --from-path src --rosdistro humble -y
executing command [sudo -H apt-get install -y ros-humble-franka-description]
[sudo] password for airplon: 
E: dpkg was interrupted, you must manually run 'sudo dpkg --configure -a' to correct the problem. 
ERROR: the following rosdeps failed to install
  apt: command [sudo -H apt-get install -y ros-humble-franka-description] failed
```

이 에러의 해결방법은 다음과 같다.
1. dpkg 설정 재개 : 중단된 설치/제거 과정을 마무리합니다
`sudo dpkg --configure -a`

2. 손상된 종속성 정리 : 깨진 패키지나 누락된 의존성을 자동으로 설치·수정합니다.
`sudo apt-get install -f`

3. 패키지 인덱스 갱신

`sudo apt-get update`

4. franka 라이브러리 설치 재시도

`sudo apt-get install -y ros-humble-libfranka`

5. rosdep 로 다시 설치: 작업 공간 루트에서

`rosdep update`
`rosdep install --from-paths src --ignore-src -r -y`

그러나 계속해서 dpkg 작업이 제대로 진행되지 않고 멈추는 문제가 발생했다.
다음과 같이 문제가 되었던 패키지를 삭제하고, 재설치한 후에 다시 dpkg를 진행하였다.
```
sudo dpkg --remove --force-remove-reinstreq ros-humble-franka-description

```
dpkg code를 실행한다.
```
sudo rm -f /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock \
         /var/cache/apt/archives/lock
sudo apt-get install -f
sudo dpkg --configure -a

```
그다음 다시 패키지를 설치해준다.
```
sudo apt-get update
sudo apt-get install ros-humble-franka-description
```

그런데 이번에는 또다른 패키지에 대해 오류가 떴다.
```
executing command [sudo -H apt-get install -y ros-humble-ros-gz]
E: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 49439 (apt-get)
N: Be aware that removing the lock file is not a solution and may break your system.
E: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), is another process using it?
ERROR: the following rosdeps failed to install
  apt: command [sudo -H apt-get install -y ros-humble-ros-gz] failed
```
이전 방식과 동일하게 삭제와 재설치를 적용한 패키지는 다음과 같다. 
```
sudo dpkg --remove --force-remove-reinstreq ros-humble-ros-gz
sudo dpkg --remove --force-remove-reinstreq libignition-gazebo6-dev
sudo dpkg --remove --force-remove-reinstreq ros-humble-franka-description
sudo dpkg --remove --force-remove-reinstreq ros-humble-ros2controlcli
sudo dpkg --remove --force-remove-reinstreq ros-humble-pinocchio

```


**Build**
```
# use the --symlinks option to reduce disk usage, and facilitate development.
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```
**Adjust Enviroment**
```
# Adjust environment to recognize packages and dependencies in your newly built ROS 2 workspace.
source install/setup.sh
```