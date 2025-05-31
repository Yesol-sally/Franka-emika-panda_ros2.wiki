본 문서는 아래의 사이트의 내용을 정리한 것입니다.

[1] https://control.ros.org/humble/doc/ros2_control/controller_manager/doc/userdoc.html


# Controller manager
'Controller Manager is the main component in the ros2_control framework. 
It manages lifecycle of controllers, access to the hardware interfaces and offers services to the ROS-world.'

ros2의 controller manager는 말 그대로 제어기 간의 연결/관리 역할을 합니다.

또한 기존 ros2의 통신은 개별적인 프로세스 실행이 되지만, ros2 controller manager의 spawner를 사용하면 하나의 프로세스로 동작이 가능합니다.


| 구분                | 일반 노드 실행                                | 스폰 (spawn)                                   |
| ------------------- | --------------------------------------------- | ----------------------------------------------- |
| 실행 단위           | 독립적인 프로세스                             | `controller_manager` 프로세스 안의 **플러그인**    |
| 커맨드/launch 사용  | `ros2 run <pkg> <exe>`, `Node(...)`           | `ros2 run controller_manager spawner <name>`    |
| 라이프사이클 관리   | launch가 start/stop                           | `controller_manager`가 configure→activate 관리  |
| 실시간 제어 주기 보장 | 노드별 스케줄러에 의존                         | 중앙 매니저가 실시간 스케줄링 관리               |

- controller_manager 는 pluginlib에서 만들어 준 객체 포인터(ControllerInterface*)를 받아서,
`on_init()` `on_configure()` `on_activate()` `update()` `on_deactivate()` 등을 메서드 호출하여 제어 합니다.


## Determinism

- Controller manager는 일반 리눅스 커널에서도 실행이 가능하지만, 하드웨어 제어의 경우 RT커널을 사용하는것을 권고합니다.

하드웨어를 제어할 때 최고의 성능을 얻으려면 컨트롤러 매니저의 메인 제어 루프에서 지터(jitter)를 가능한 한 최소화해야 합니다. 일반적인 리눅스 커널은 계산 처리량(computational throughput)에 최적화되어 있어 하드웨어 제어에는 적합하지 않습니다. 가장 손쉬운 커널 옵션으로는 Real-time Ubuntu 22.04 LTS Beta나 Debian Bullseye용 linux-image-rt-amd64가 있습니다.
- 여기서 jitter 란, 디지털 신호 전송 시 clock의 주파수가 원하는 주파수보다 느리거나 빠른경우 발생하는 오차를 의미합니다.

https://community.element14.com/learn/learning-center/the-tech-connection/b/blog/posts/what-is-jitter

실시간 커널이 설치되어 있다면, 컨트롤러 매니저의 메인 스레드는 우선순위(priority) 50으로 SCHED_FIFO 스케줄 정책을 설정하려고 시도합니다. 기본 설정에서는 사용자가 이렇게 높은 우선순위를 지정할 권한이 없습니다. 따라서 사용자가 이러한 권한을 갖도록 하려면, ‘realtime’이라는 이름의 그룹을 추가하고 로봇을 제어하는 사용자를 이 그룹에 포함시키면 됩니다.

```
$ sudo addgroup realtime
$ sudo usermod -a -G realtime $(whoami)
```

Afterwards, add the following limits to the realtime group in /etc/security/limits.conf:

```
@realtime soft rtprio 99
@realtime soft priority 99
@realtime soft memlock unlimited # Franka emika 구동시 102400
@realtime hard rtprio 99
@realtime hard priority 99
@realtime hard memlock unlimited # Franka emika 구동시 102400
```
위 과정은 RT kernel 설치 후 적용하는 과정에서도 확인가능합니다.


## Subscribers

본 페이지에서는 controller manager가 subscribe하는 topic에 대해 설명합니다.

우선 controller manager는 **하나의 subscriber**만 가집니다.
```
~/robot_description [std_msgs::msg::String]
```

- `~/robot_description` : ~ 기호는 노드의 namespace를 가리킵니다. controller_manager 노드 실행 시 노드 이름이 controller_manager라면 실제 토픽이름은
`/controller_manager/robot_description` 으로 해석됩니다.

- `[std_msgs::msg::String]` : 해당 토픽의 메시지 타입을 의미합니다. (URDF XML 문자열 자체를 담은 단순 String 메시지를 받게됩니다.)

  - 일반적으로 robot_state_publisher 패키지가 URDF를 /robot_description 토픽(std_msgs/msg/String)으로 publish 해 주면, controller_manager는 이 문자열을 받아서 하드웨어 인터페이스에 맞춰 내부 구동을 설정하게 됩니다.

### 하나의 subscriber 만 가지는 이유?

controller_manager(정확히는 ros2_control_node)는 자체적으로 하드웨어 인터페이스를 초기화하기 위해 로봇의 URDF 정보만 필요합니다.
그 외에 /joint_states를 읽거나 제어 명령을 수신하는 구독자는 controller_manager 노드 내부가 아니라,
실제 하드웨어 인터페이스나 로봇 제어 쪽 노드(robot_state_publisher, joint_state_broadcaster, ros2_control 커스텀 하드웨어 드라이버)에서 별도로 구현됩니다.

다시한번 강조하자면, controller_manager는 “하드웨어와 컨트롤러를 연결해 주는 매니저” 역할을 합니다.
URDF 정보를 먼저 받아서 하드웨어 topology(구조, 배치)를 로드한 뒤 하드웨어 드라이버가 구독하는 /joint_states 등을 통해 실제 조인트 상태를 읽고,
컨트롤러가 publish/subscribe 방식으로 명령을 주고받도록 내부에서 연결해줍니다.

```
┌──────────────────────────────┐
│         Controller           │   ←─ 액션/토픽을 통해 목표(trajectory, cmd_vel 등) 수신
│ (joint_trajectory_controller)│  
│  (diff_drive_controller 등)   │
└───────▲──────────▲───────────┘
        │          │
        │   call/update() 주기  
        │          │            
        │     **Controller Manager(ros2_control_node)**     
        │          │            
        ▼          ▼            
┌──────────────────────────────┐ 
│     Hardware Interface       │  ←─ 전용 입출력 메커니즘 구현
│ (EthercatSystemInterface 등)  │ 
└───────▲─────────▲────────────┘ 
        │         │            
        │ read()  │ write()     
        │         │             
        ▼         ▼             
┌──────────────────────────────┐ 
│     실제 로봇 하드웨어            │ 
│ (모터 드라이버, 센서 보드 등 )     │
└──────────────────────────────┘ 
```

### remapping 을 하는 이유?
다음은 launch 파일에서 controller manager를 적용한 예시 코드 입니다. 코드를 보면 remapping 이라는 것이 있는데 무슨 역할을 하는 것 일까요..!

remapping 의 사용목적은 아래의 사이트를 보면 다양하다는 것을 알수있습니다. 이 문서에서는 예제 코드에서의 목적만을 설명하겠습니다.

https://design.ros2.org/articles/static_remapping.html
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    control_node = Node(
        package="controller_manager",
        executable="ros2_control_node",
        parameters=[robot_controllers],  # controller config YAML
        output="screen",
        remappings=[
            ("~/robot_description", "/robot_description"),
        ],
    )

    return LaunchDescription([
        control_node,
        # …(다른 노드들: robot_state_publisher 등)…
    ])
```

**우선 remapping은 topic의 이름을 바꾸는 것입니다.**

(service, action 도 가능한데 사실 이 두가지도 topic기반 통신으로 구성되어 있습니다.)

위 코드에서의 remapping은 `~/robot_description` 를 `/robot_description` 으로 바꾸겠다는 의미입니다.
여기서 `~`는 해당 노드에서의 namespace를 의미합니다.
즉 상대경로를 나타내는 `~/robot_description` 를 절대경로인 `/robot_description`으로 바꾸어 줍니다.

만약 절대경로를 사용한다면, 간단하기도 하고 remapping을 하지 않아도 된다는 장점이 있습니다.
그러나 동일한 코드를 사용하는 여러대의 로봇(instance)을 한번에 띄워야 하는 경우에는 상대경로를 활용하는 것이 필요합니다.
이러한 경우 namespace로 각각의 로봇을 구분하게 되기 때문에 상대경로의 토픽이름을 사용합니다.

한편 publisher에서 보내는 topic을 받으려면 Subscriber에 정의된 topic의 이름이 동일해야 했습니다.
따라서 만약 subscriber에서 topic이름 변경 시 publisher의 topic이름도 동일하게 해야 합니다.

위 예시에서는 하나의 topic만 있었지만 아래와 같이 여러개의 topic을 remapping 할수있습니다.
```python
        remappings=[
            ("~/robot_description", "/robot_description"),
            ("~/joint_states", "/joint_states"),
            ("~/controller/command", "/robot_controller/command"),
        ],
```

## Parameters

다음은 controller manager에 전달되는 파라미터에 관한 내용 입니다.

파라미터는 yaml 파일에 저장이 되어있으며, 아래의 launch file code에 `parameters=[robot_controllers]`으로 적용된것을 확인할 수 있습니다.

즉 아래 코드는 yaml파일의 내용이 ros2_control_node로 전달되도록 합니다.
```python
def generate_launch_description():
    control_node = Node(
        package="controller_manager",
        executable="ros2_control_node",
        parameters=[robot_controllers],  # controller config YAML
        output="screen",
        remappings=[
            ("~/robot_description", "/robot_description"),
        ],
    )
```

1. `hardware_components_initial_state` : 하드웨어 컴포넌트의 (load/configure/activate)를 수행하기 위한 하드웨어 interface의 초기 파라미터 값
```yaml
hardware_components_initial_state:
  unconfigured:
    - "arm1"   # load만 수행, configure·activate 보류
    - "arm2"
  inactive:
    - "base3"  # load+configure 수행, activate만 보류
```
  - 목록에 없으면 load → configure → activate를 한 번에 수행
  - unconfigured에 있으면 로드만 수행하고 configure·activate는 보류
  - inactive에 있으면 로드+구성만 수행하고 activate는 보류

2. `robot_description (Deprecated)` : 이전에는 URDF XML 문자열을 직접 파라미터로 넘겨받아 사용했으나 이러한 방식은 중단되었으며
대신 robot_state_publisher가 퍼블리시하는 ~/robot_description 토픽을 구독하여 URDF 정보를 얻습니다.

3. `update_rate` : double 자료형으로 작성하며 컨트롤러 매니저의 실시간 제어 루프 주파수(Hz) 설정합니다.
    > 하드웨어 상태 읽기(read) → 컨트롤러 업데이트(update) → 하드웨어 명령 쓰기(write) → (1 / update_rate)초 대기 → 반복
    - 주의사항: 너무 낮으면 응답이 느려지고, 너무 높으면 과부하 발생 위험: RT 커널 환경에서 지터(jitter) 최소화가 중요

4. `<controller_name>.type` : 컨트롤러마다 개별 선언(string)하며 pluginlib을 통해 로드할 컨트롤러 클래스 이름을 지정합니다.
    - 이때 해당 클래스가 plugin.xml(또는 package.xml)을 통해 정확히 등록되어 있어야 합니다.
```yaml
arm_controller:
  type: effort_controllers/JointGroupEffortController #이 플러그인 클래스를 찾아 로드!
  joints:
    - joint1
    - joint2
  pid_gains:
    joint1: {p: 50.0, i: 0.1, d: 1.0}
    joint2: {p: 60.0, i: 0.1, d: 1.5}
```

## Helper scripts
다음은 ros2_control 패키지에 포함된 파이썬 실행 파일들(유틸리티 스크립트) 입니다.

빌드 이후에는 `ros2 run controller_manager spawner <controller_name>`과 같이 단독으로 사용 가능합니다.

There are two scripts to interact with controller manager from launch files:

- `spawner` - loads, configures and start a controller on startup.

- `unspawner` - stops and unloads a controller.

- `hardware_spawner` - activates and configures a hardware component.

```
ros2 run controller_manager hardware_spawner <hardware_name> --activate # configure + activate
# 또는 --configure 옵션을 주면 “단계별” 동작 설정이 가능합니다.
```

## rqt_controller_manager

A GUI tool to interact with the controller manager services to be able to switch the lifecycle states of the controllers as well as the hardware components.