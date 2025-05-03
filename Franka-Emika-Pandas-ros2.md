아래의 코드를 그대로 실행한 과정이다.
https://github.com/frankaemika/franka_ros2/blob/humble/README.md

**Also install the Development Tools package:**

```
sudo apt install ros-dev-tools
```
**Installing the Desktop or Bare Bones should automatically source the ROS2 environment but, under some circumstances you may need to do this again:**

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
# **Detect and install project dependencies**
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
를 실행하면 아래와 같은 에러가 떴는데,문제가 있는 패키지를 삭제(아래의 경우 `ros-humble-franka-description`)하여도 또다른 문제 패키지가 오류로 등장하였다.
```
rosdep install -i --from-path src --rosdistro humble -y
executing command [sudo -H apt-get install -y ros-humble-franka-description]
[sudo] password for airplon: 
E: dpkg was interrupted, you must manually run 'sudo dpkg --configure -a' to correct the problem. 
ERROR: the following rosdeps failed to install
  apt: command [sudo -H apt-get install -y ros-humble-franka-description] failed
```
## 해결방법

### 1. dpkg·apt 프로세스 종료 & 잠금 파일 제거
```
sudo killall dpkg apt apt-get || true
sudo rm -f /var/lib/dpkg/lock-frontend \
          /var/lib/dpkg/lock \
          /var/cache/apt/archives/lock
```
###  2. 디스크 여유 공간 확인 및 캐시 비우기
```
df -h
sudo apt-get clean
```
### 3. dpkg 상태 파일 복구
```
sudo cp /var/lib/dpkg/status /var/lib/dpkg/status.bak
sudo cp /var/lib/dpkg/status-old /var/lib/dpkg/status
```
###  4. 반쪽 설치된 패키지 확인
```
echo "=== 반쪽 설치된 패키지 목록 ==="
dpkg -l | grep -E '^(iU|iF|H|RC)'
```
###  5. 문제 패키지 강제 제거 (모두 한 번에)
```
dpkg -l \
  | grep -E '^(iU|iF|H|RC)' \
  | awk '{print $2}' \
  | xargs sudo dpkg --remove --force-remove-reinstreq 
```
개별적으로 삭제도 가능하다.
```
sudo dpkg --remove --force-remove-reinstreq ros-humble-franka-description
```
###  6. 깨진 의존성 복구 & 설정 마무리
```
sudo apt-get install -f -y
sudo dpkg --configure -a
```
###  7. APT 캐시·리스트 초기화 & 업데이트
```
sudo rm -rf /var/lib/apt/lists/*
sudo apt-get update
```
###  8. Universe 저장소 활성화 & ROS 2 apt 설정
```
sudo apt-add-repository universe -y
sudo apt-get update

sudo apt-get install -y curl gnupg lsb-release
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
  http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

sudo apt-get update
```
###  9. rosdep 재실행
```
rosdep install --from-paths src --ignore-src --rosdistro humble -y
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