> **[예상 목차]**
> 1. Overview
>    * 1-0). 작동 개념
>    * 1-1). libfranka 와 franka_ros2
>    * 1-2). 통신 프로토콜
>    * 1-3). Franka control interface
>    * 1-4). RT kernel이란?
> 2. 설치과정
>    - 2-0). Version 확인
>    - 2-1). Linux
>    - 2-2). RT Kernel
>    - 2-3). franka_ros2, libfranka
>    - 2-4). robot_system_version upgrade
>    - 2-5). Getting started(network, ethernet setting)
> 3. 기본 사용방법

### 참고
아래 사이트의 내용을 기반으로 작성하였습니다.

[1] https://frankaemika.github.io/docs/overview.html

[2] https://github.com/frankaemika/libfranka?tab=readme-ov-file

[3] 
# 1. Overview
## 1-0). 작동 개념
아래의 그림에서 franka emika의 동작방식을 이해해볼 수 있습니다.
![image](https://github.com/user-attachments/assets/478abfd7-8a5c-49f5-ae5c-53536d1892fa)

그림의 상단에 있는 **Workstation PC** 으로부터 **franka_ros**, **libfranka**가 순차 실행되어 **Ethernet**을 통해 command가 전달되고 

**Franka Control Interface**(controller → robot)가 작동하게 됩니다. (여기서 Hand는 Nonreal time, Body의 경우 real time)

이제 각 부분에서 어떤 역할을 하게 되는지 알아보도록 하겠습니다!

## 1-1). franka_ros2와 libfranka
### franka_ros2

- ROS(Robot Operating System)는 로봇 애플리케이션 개발을 단순화/모듈화하기 위해 고안된 오픈소스 프레임워크입니다. 
흔히 “Operating System”이라는 이름을 가지지만, 실제로는 로봇 소프트웨어를 구성하는 다양한 라이브러리와 도구, 통신 미들웨어를 제공하는 개발 플랫폼이라고 보는 것이 정확합니다.
    - Node 단위로 기능을 나누어 개발하므로, 코드 모듈화가 되어 재사용에 용이합니다.
    - 하드웨어 별로 드라이버를 일일이 작성하지 않아도, 서로 다른 언어로 작성되어 있더라도 ROS 표준 메시지 인터페이스(JointState, Twist, LaserScan 등)를 맞추면 데이터 통신이 가능합니다.
    - ros2부터는 DDS 기반 네트워크 설정을 통해 QoS, 보안, 멀티캐스트 등을 세밀하게 튜닝가능합니다. 
    - 시각화(rviz, rqt), 데이터 녹화(rosbag), 시뮬레이션(Gazebo/IGN) 등 다양한 도구를 제공합니다.
    - Colcon(CMake 기반)으로 패키지 의존성을 자동으로 분석하고 빌드해 줍니다.

https://www.ros.org/blog/ecosystem/

즉, franka_ros2 는 ros기반으로 작성된 패키지들로 다양한 예시 코드를 포함하고 있습니다.

코드에는 여러 launch 파일이 있는데, gazebo를 통한 시뮬레이션을 수행하거나, 실제 로봇을 구동시키는 코드가 포함되어 있습니다.

여기서 실제 로봇 구동 시 적용 될 low level 라이브러리가 바로 libfranka 입니다.

자세한 예시는 아래의 페이지를 참고해주세요.

https://github.com/Yesol-sally/Franka-emika-panda_ros2/wiki/ROS-2-%EA%B8%B0%EB%B3%B8%EA%B0%9C%EB%85%90

https://github.com/Yesol-sally/Franka-emika-panda_ros2/wiki/Franka-emika-pandas-ROS2-example-(1)

### libfranka
공식 사이트에 따르면 libfranka는 **C++ library that provides low-level control** 이라고 설명되어 있습니다.

구체적으로는, 다음의 기능을 수행합니다.
- execute non-realtime commands to control the Hand and configure Arm parameters.
- execute realtime commands to run your own 1 kHz control loops.
- read the robot state to get sensor data at 1 kHz.
- access the model library to compute your desired kinematic and dynamic parameters.





## 1-2). 통신 프로토콜

## 1-3). Franka control interface

## 1-4). RT kernel이란?


