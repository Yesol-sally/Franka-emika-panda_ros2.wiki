## Controller manager
'Controller Manager is the main component in the ros2_control framework. 
It manages lifecycle of controllers, access to the hardware interfaces and offers services to the ROS-world.'

https://control.ros.org/humble/doc/ros2_control/controller_manager/doc/userdoc.html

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

- Controller manager는 일반 리눅스 커널에서도 실행이 가능하지만, 하드웨어 제어의 경우 RT커널을 사용하는것을 권고합니다.

