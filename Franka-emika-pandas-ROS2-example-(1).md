이 문서는 아래의 코드를 기반으로 ROS2 파일의 역할/구조를 설명합니다.
각 파일에 대한 구체적인 설명은 Franka emika pandas ROS2 example (2), (3)에 정리하였습니다.

[1] https://github.com/frankaemika/franka_ros2

패키지에 대한 설명은 아래의 사이트를 참고해주세요.

[2] https://frankaemika.github.io/docs/franka_ros2.html

# 기본 작동방식
본 문서에서는 Cartesian Orientation Example 을 기반으로 각 파일의 역할과 전반적인 동작을 살펴보고자 합니다.

공식 사이트 [2]에서는 로봇의 시뮬레이션 튜토리얼로써 `franka bringup` 패키지의 launch 파일을 실행하도록 설명하고 있습니다.
```
ros2 launch franka_bringup cartesian_orientation_example_controller.launch.py arm_id:=fr3 robot_ip:=<fci-ip>
```

또한 이 launch 파일에서는 `franka_example_controllers` 패키지의 `cartesian_orientation_example_controller.cpp`의 기능을 하는 컨트롤러가 spawn 됩니다.
```
Node(
  package='controller_manager',
  executable='spawner',
  arguments=['cartesian_orientation_example_controller'],
  output='screen',
),
```
* `package = 'controller_manager'`
→ ROS 2 패키지 중 “controller_manager”

* `executable = 'spawner'`
→ 그 패키지에 들어 있는 바이너리(spawner)를 실행하라는 뜻

* `arguments = ['cartesian_orientation_example_controller']`
→ spawner 프로그램에 “이름(name)이 cartesian_orientation_example_controller 인 컨트롤러를 로드해 달라” 고 전달

위 코드는 `ros2 run controller_manager spawner cartesian_orientation_example_controller` 명령어와 동일한 역할을 합니다.
명령어 수행 시, 다음과 같은 기능을 수행합니다.

> 1. **controller_manager**가 **pluginlib**에 “cartesian_orientation_example_controller 라는 이름의 플러그인 클래스 로드해 줘” 요청
> 2. pluginlib는 설치된 franka_example_controllers_plugins.xml 에서 <class name="cartesian_orientation_example_controller"> 항목을 찾고, 매핑된 .so 파일에서 C++ 클래스를 동적 로드
> 3. 컨트롤러 객체 생성 → **controller_manager**가 on_init() → on_configure() → on_activate() → 매 주기 update() 를 통해 제어기 동작

즉 launch 파일의 Node(executable='spawner', …) 은
→ “controller_manager 안에 플러그인 객체를 생성(spawn)하라”는 명령을 내리는 역할을 합니다.

* 이때, **spawner** 는 ros2에서 제공하는 **controller manager** 플러그인 사용 시, 플러그인 클래스(컨트롤러)를 불러오는 기능을 합니다.

* **pluginlib** 는 런타임에 클래스(플러그인)를 동적으로 로드”하기 위한 라이브러리 입니다.

* 이 ROS에서 사용되는 플러그인을 RQt라고 합니다.(문서 하단에 정리)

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
- ([controller manager](https://github.com/Yesol-sally/Franka-emika-panda_ros2/wiki/ros2-controller-manager)에 추가로 정리하였습니다.)

## pluginlib
ros2 controller manager에서 spawn 시에, 플러그인 클래스를 불러오기 위해 사용되는 라이브러리 입니다.

pluginlib is a C++ library for loading and unloading plugins from within a ROS package. Plugins are dynamically loadable classes that are loaded from a runtime library (i.e. shared object, dynamically linked library). With pluginlib, one does not have to explicitly link their application against the library containing the classes

https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Pluginlib.html

이때 어떤 .so 라이브러리에 어떤 C++ 클래스를 담아두었는지(Plugins XML에서) 찾고 런타임에 객체를 생성해 줍니다.

> 1. 런타임에 pluginlib가 plugins.xml 을 읽어 <class name="…"> 항목 파싱
> 2. controller_manager 같은 클라이언트가 “이름(name)으로 로드해 달라” 요청
> 3. pluginlib가 해당 .so에서 그 C++ 클래스를 찾아 인스턴스 생성

여기서, 주목할 점이 한가지 있습니다. 바로 xml 파일에서 플러그인 클래스를 찾는다는 점 입니다.

실제로 `franka_example_controllers` 패키지를 보면, xml 파일이 2개인데 그 이유가 바로 pluginlib 이 사용할 정보를 제공하는 plugin xml 파일이 존재하기 때문입니다.

controller manager 사용 시 추가적으로 작성할 부분은 xml 파일로, CMakeLists 등에서 추가작성 되어야 할 내용은 없습니다.

## Package file
이 부분은 아래의 사이트의 내용을 그대로 정리한 것입니다.
- [출처] [022 패키지 파일 (환경 설정, 빌드 설정) (오픈소스 소프트웨어 & 하드웨어: 로봇 기술 공유 카페 (오로카))](https://cafe.naver.com/openrt/24422) | 작성자 [표윤석](https://cafe.naver.com/openrt.cafe?iframe_url=%2Fca-fe%2Fcafes%2F25572101%2Fmembers%2FBYP3EQTyF498tje8XzmemQ)

Package 파일에는 패키지 설정파일 `package.xml`, 빌드 설정 파일 `CMakeLists.txt`, 파이썬 패키지 설정 파일 `setup.py`, 파이썬 패키지 환경 설정 파일 `setup.cfg`, RQt 플러그인 설정 파일 `plugin.xml`, 패키지 변경로그 파일 `CHANGELOG.rst`, 라이선스 파일 `LICENSE`, 패키지 설명 파일 `README.md` 등이 있습니다.

### package.xml
패키지 정보(패키지 이름, 저작자, 라이선스, 의존성, 빌드 툴)를 기술하며 xml 형식을 사용하고, 파일명은 `package.xml`을 사용한다. ROS 패키지의 필수 파일로 각 패키지당 무조건 1개의 패키지 설정 파일 (package.xml)을 포함하고 있다.

### plugins.xml
RQT 플러그인으로 패키지를 작성할 때의 필수 구성 요소로 XML 태그로 각 속성을 기술하는 파일이다.

### CmakeLists.txt
ROS 2의 빌드 시스템인 ament[7]에서는 C++ 프로그래밍 언어를 사용한 패키지나 **RQt Plugin**의 경우 CMake(Cross Platform Make)를 이용하고 있고 패키지 폴더의 `CMakeLists.txt`라는 파일에 빌드 환경을 기술하여 사용하고 있다. 이 빌드 설정 파일에 실행 파일 생성, 의존성 패키지 우선 빌드, 링크 생성 등을 설정하게 되어 있다. ROS에서 CMake를 이용하는 이유는 ROS 패키지를 멀티 플랫폼에서 빌드할 수 있게 하기 위함이다. Make가 유닉스 계열만 지원하는 것과 달리, CMake는 유닉스 계열인 리눅스, BSD, OS X뿐만 아니라 윈도우즈 계열도 지원하기 때문이다. 또한 CMakeLists.txt은 Visual Studio, Eclipse, Qt Creator 등 다양한 IDE에서 기본으로 지원하여 쉽게 사용할 수 있다.

### setup.py
이 파일은 순수한 `ROS 2 Python` 패키지에서만 사용하는 배포를 위한 설정 파일로 `ROS 2 C++` 패키지의 `CMakeLists.txt`과 `package.xml`의 기능을 한다고 생각하면 된다. 파일명으로는 `setup.py`을 사용한다. `ROS 2 Python` 패키지에서는 `CMakeLists.txt`은 사용하지 않고 이 파일을 사용한다. 단, `package.xml`파일은 `ROS` 패키지의 필수 구성 요소이기에 비슷한 내용을 기입하더라도 패키지에 포함시켜야 한다. `setup.py`은 setuptools을 사용하여 다양한 배포를 위한 설정을 한다.

즉, c++ 패키지의 경우 CmakeList, python의 경우 setup.py를 이용해서 빌드 스크립트를 작성하며 package.xml 파일은 동일하게 요구된다.
| 구분            | C++ 패키지 (ros2_control, rqt 플러그인 등)       | Python 패키지 (rqt_py, 각종 스크립트)        |
| --------------- | ----------------------------------------------- | -------------------------------------------- |
| 메타데이터      | `package.xml`                                   | `package.xml`                                |
| 빌드 스크립트   | `CMakeLists.txt`                                | `setup.py` (+ optional `setup.cfg`)          |
| 빌드 백엔드     | `ament_cmake`                                   | `ament_python`                               |
| 빌드 커맨드     | `colcon build --packages-select <pkg>`          | `colcon build --packages-select <pkg>`       |
| 결과 산출물     | 공유 라이브러리 (`.so`), 실행 파일, XML         | Python 모듈 설치, 스크립트 실행 파일         |

## RQt plugin
이 부분은 아래의 사이트의 내용을 그대로 정리한 것입니다.
- [출처] [015 ROS의 종합 GUI 툴 RQt (오픈소스 소프트웨어 & 하드웨어: 로봇 기술 공유 카페 (오로카))](https://cafe.naver.com/openrt/24231) | 작성자 [표윤석](https://cafe.naver.com/openrt.cafe?iframe_url=%2Fca-fe%2Fcafes%2F25572101%2Fmembers%2FBYP3EQTyF498tje8XzmemQ)

RQt (ROS + Qt)는 플러그인 형태로 다양한 도구와 인터페이스를 구현할 수 있는 그래픽 사용자 인터페이스(GUI, Graphical User Interface) 프레임 워크이며 다양한 목적의 GUI 툴을 모아둔 ROS의 종합 GUI 툴박스이다.

- RQt는 Qt를 기반으로 하고 있기에 Qt의 특징인 크로스 플랫폼과 다양한 프로그래밍 언어 지원이라는 특징을 그대로 반영한다.
- 잘 알려진 rqt_graph, Bag, Moveit! Monitor(MoveIt의 데이터 확인), RViz 등도 Rqt 플러그인 중에 하나이고, 컨트롤러를 관리하는 Controller Manager도 이 중 하나이다.