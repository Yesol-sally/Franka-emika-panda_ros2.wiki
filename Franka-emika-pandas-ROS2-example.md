이 문서는 아래의 코드를 기반으로 ROS2 파일의 역할/구조를 설명합니다.

[1] https://github.com/frankaemika/franka_ros2

패키지에 대한 설명은 아래의 사이트를 참고해주세요.

[2] https://frankaemika.github.io/docs/franka_ros2.html

# 기본 작동방식
본 문서에서는 Cartesian Orientation Example 코드를 기반으로 기초 코드를 살펴보고자 합니다.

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

> 1. **controller_manager** 프로세스가 **pluginlib**에 “cartesian_orientation_example_controller 라는 이름의 플러그인 클래스 로드해 줘” 요청
> 2. pluginlib는 설치된 franka_example_controllers_plugins.xml 에서 <class name="cartesian_orientation_example_controller"> 항목을 찾고, 매핑된 .so 파일에서 C++ 클래스를 동적 로드
> 3. 컨트롤러 객체 생성 → on_init() → on_configure() → on_activate() → 매 주기 update()

즉: launch 파일의 Node(executable='spawner', …) 은
→ “controller_manager 안에 플러그인 객체를 생성(spawn)하라”는 명령을 내리는 역할을 합니다.


* 이때, **spawner** 는 ros2에서 제공하는 **controller manager** 패키지 사용 시, 플러그인 클래스(컨트롤러)를 불러오는 기능을 합니다.

* **pluginlib** 는 런타임에 클래스(플러그인)를 동적으로 로드”하기 위한 라이브러리 입니다.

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
| 하드웨어 인터페이스 | 토픽·서비스·액션 통해 간접 제어               | `ros2_control_node`의 인터페이스 직접 loan       |
| 유연성              | 코드 재빌드 없이 노드 교체 가능                | 플러그인 XML 수정·install 후 launch만 변경       |



## pluginlib
ros2 controller manager에서 spawn 시에, 플러그인 클래스를 불러오기 위해 사용되는 라이브러리 입니다.
https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Pluginlib.html

이때 플러그인 클래스를 찾기 위해 어떤 .so 라이브러리에 어떤 C++ 클래스를 담아두었는지(XML로) 찾고 런타임에 객체를 생성해 줍니다.

> 1. 런타임에 pluginlib가 plugins.xml 을 읽어 <class name="…"> 항목 파싱
> 2. controller_manager 같은 클라이언트가 “이름(name)으로 로드해 달라” 요청
> 3. pluginlib가 해당 .so에서 그 C++ 클래스를 찾아 인스턴스 생성

여기서, 주목할 점이 한가지 있습니다. 바로 xml 파일에서 플러그인 클래스를 찾는다는 점 입니다.

실제로 `franka_example_controllers` 패키지를 보면, xml 파일이 2개인데 그 이유가 바로 pluginlib 이 사용할 정보를 제공하는 plugin xml 파일이 존재하기 때문입니다.

controller manager 사용 시 추가적으로 작성할 부분은 xml 파일로, CMakeLists 등에서 추가작성 되어야 할 내용은 없습니다.

## Package file
이 부분은 아래의 사이트의 내용을 정리한 것입니다.
- [출처] [022 패키지 파일 (환경 설정, 빌드 설정) (오픈소스 소프트웨어 & 하드웨어: 로봇 기술 공유 카페 (오로카))](https://cafe.naver.com/openrt/24422) | 작성자 [표윤석](https://cafe.naver.com/openrt.cafe?iframe_url=%2Fca-fe%2Fcafes%2F25572101%2Fmembers%2FBYP3EQTyF498tje8XzmemQ)

Package 파일에는 패키지 설정파일 `package.xml`, 빌드 설정 파일 `CMakeLists.txt`, 파이썬 패키지 설정 파일 `setup.py`, 파이썬 패키지 환경 설정 파일 `setup.cfg`, RQt 플러그인 설정 파일 `plugin.xml`, 패키지 변경로그 파일 `CHANGELOG.rst`, 라이선스 파일 `LICENSE`, 패키지 설명 파일 `README.md` 등이 있습니다.
간단히 3가지 파일에 대해서만 기능을 확인해보겠습니다.

### package.xml



### plugins.xml 

### CmakeLists.txt



<img src="https://github.com/user-attachments/assets/c4a9ae91-7fe5-4618-835f-b22291bad876" width = "200" height = "500">
<img src = "https://github.com/user-attachments/assets/b4764d77-73f9-47cd-97ac-bd5974e938d1" width = "200" height = "500">


# 1) franka_example_controllers
```
franka_example_controllers/
├── .vscode/
├── include/
├── src/
├── CMakeLists.txt
├── franka_example_controllers.xml
└── package.xml
```

## 1-1) vscode.
이 폴더는 **VS Code를 편리하게 쓰기 위한 IDE(Visual Studio Code) 설정**으로, 워크스페이스를 열면,  VS Code Python/C++ 확장, CMake Tools 확장, Dev Container 확장 등에 의해서 자동으로 생성된다.

위 폴더에는 c_cpp_properties.json 및 setting.json이 존재한다.
- JSON 파일이란 : 시스템 간의 데이터 전송 시 정해진 규칙 또는 포맷이 정의된 파일 형식중 하나이다.(xml, yaml도 있음)
  - YAML 모델이 JSON 보다 좀 더 복잡하기 때문에 파싱하고 생성하는데 YAML이 더 느리다.
    - 출처: [https://inpa.tistory.com/entry/YAML-📚-yaml-개념-문법-이해하기-💯-총정리](https://inpa.tistory.com/entry/YAML-%F0%9F%93%9A-yaml-%EA%B0%9C%EB%85%90-%EB%AC%B8%EB%B2%95-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0-%F0%9F%92%AF-%EC%B4%9D%EC%A0%95%EB%A6%AC) [Inpa Dev 👨‍💻:티스토리]

### c_cpp_properties.json

VS Code가 어떤 경로에서 헤더를 찾고 어떤 언어 표준으로 코드를 분석할지 알려주는 역할을 한다.
```json
{
  "configurations": [
    {
      "name": "ROS",
      "browse": {
        "databaseFilename": "${default}",
        "limitSymbolsToIncludedHeaders": false
      },
      "includePath": [
        "/home/airplon/.../install/franka_robot_state_broadcaster/include/**",
        "/home/airplon/.../install/franka_example_controllers/include/**",
        // (중략) …
        "/usr/include/**"
      ],
      "compilerPath": "/usr/bin/gcc",
      "intelliSenseMode": "gcc-x64", #분석엔진모드
      "cStandard": "gnu11", ##c언어 표준버전
      "cppStandard": "c++14" ##cpp 표준버전
    }
  ],
  "version": 4
}

```

### setting.json

VS Code 내부 Python 확장의 동작을 세밀하게 조정한다.
ROS 2 패키지 설치 시 생성된 Python 모듈(.dist-packages)을
VS Code가 인식하게 해서 import franka_gripper 등 자동완성,정적 타입 분석 오류 감소를 지원한다.
```json
{
  "python.autoComplete.extraPaths": [
    "/home/airplon/.../install/franka_gripper/.../dist-packages",
    "/home/airplon/.../install/franka_msgs/.../dist-packages",
    "/opt/ros/humble/lib/python3.10/site-packages",
    "/opt/ros/humble/local/lib/python3.10/dist-packages"
  ],
  "python.analysis.extraPaths": [
    "/home/airplon/.../install/franka_gripper/.../dist-packages",
    "/home/airplon/.../install/franka_msgs/.../dist-packages",
    "/opt/ros/humble/lib/python3.10/site-packages",
    "/opt/ros/humble/local/lib/python3.10/dist-packages"
  ]
}

```
- `autoComplete.extraPaths`: 자동완성 엔진에 추가할 파이썬 모듈 검색 경로
- `analysis.extraPaths`: 정적 분석(pyright 등)에 포함할 경로


## 1-2) /include(.hpp), /src(.cpp)

### cartesian_orientation_example_controller.hpp

<img src = "https://github.com/user-attachments/assets/f8af1742-ad6e-46aa-bd76-f10611ad5270" width = "600" height = "600">

### C++에서 `::` 와 `:` 의 역할

**1. 스코프 해석 연산자 `::`**
  C++에서 **스코프(scope)** 를 명시적으로 가리킬 때 쓰는 연산자입니다.  
- **용법**  
  - **네임스페이스** 접근:  
    ```cpp
    // std 라는 namespace 안의 string 타입
    std::string s;
    ```
  - **클래스** 내부 타입·정적 멤버 접근:  
    ```cpp
    class Foo { public: static int x; };
    int v = Foo::x;
    ```
  - **중첩 네임스페이스/클래스** 연결:  
    ```cpp
    A::B::C::Type  // A 네임스페이스 안의 B 네임스페이스 안의 C 클래스 안의 Type
    ```

---

**2. 상속·초기화 리스트의 `:`**

- **클래스 상속**  
```cpp
  // Derived는 Base를 상속한다.
  class Derived : public Base { ... };
```


### `std::` 의 역할

**네임스페이스(namespace) 지정자**  
   - C++ 표준 라이브러리의 모든 식별자(함수·클래스·상수 등)는 **`std`**라는 네임스페이스 안에 들어 있습니다.  
   - `std::`를 붙인다는 건 “표준 라이브러리(`std`) 안의 ○○를 쓰겠다”는 의미입니다.


### namespace 란? 

```cpp
namespace franka_example_controllers {
class CartesianOrientationExampleController : public controller_interface::ControllerInterface {
```

위 코드에서 `namespace`는 소속을 만들어 함수나 구조체의 이름 충돌을 방지하는 역할을 한다.
아래와 같이 동일한 함수를 쓰더라도, namespace가 다르기 때문에 구분이 가능해진다.

```cpp
using namespace std;
 
namespace A {
    void printAll() {
        cout << "A의 printAll 함수" << endl;
    }
}
 
namespace B {
    void printAll() {
        cout << "B의 printAll 함수" << endl;
    }
}
출처: https://blockdmask.tistory.com/474 [가면 뒤의 기록:티스토리]
```


### hpp 코드 분석

```cpp
#pragma once
```

위 코드는 해더가 중복되는 것을 방지한다.

```cpp
using CallbackReturn = rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn; 
```
using 을 쓰면 alias와 같이 타입에 대해 별칭을 붙일 수 있다. 
`rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn`는 Type을 뜻한다.



`class CartesianOrientationExampleController : public controller_interface::ControllerInterface`는
class에 대해 `public controller_interface`안의 ControllerInterface 가 상속되어있음을 의미한다.


```cpp
public:
  [[nodiscard]] controller_interface::InterfaceConfiguration command_interface_configuration() const override;
  [[nodiscard]] controller_interface::InterfaceConfiguration state_interface_configuration() const override;
  controller_interface::return_type update(const rclcpp::Time& time,
                                           const rclcpp::Duration& period) override;
  CallbackReturn on_init() override;
  CallbackReturn on_configure(const rclcpp_lifecycle::State& previous_state) override;
  CallbackReturn on_activate(const rclcpp_lifecycle::State& previous_state) override;
  CallbackReturn on_deactivate(const rclcpp_lifecycle::State& previous_state) override;
```

`public:` 에 해당하는 것은 클래스 외부에서 호출할 수 있는 함수나 메서드, 변수를 나열한다.
- 주요 메서드 
  - command_interface_configuration() : “어떤 명령 포트(인터페이스)를 사용할지”를 반환
  - state_interface_configuration() : “어떤 상태 포트(인터페이스)를 읽어올지”를 반환
  - update(time, period) : 매 컨트롤 사이클마다 호출 → 실제 제어 알고리즘 수행
  - 라이프사이클 콜백(on_init 등) : 노드 상태 전이(init → configure → activate → deactivate) 시 리소스 할당·정리

- C++ 키워드
  - override: 부모 메서드 재정의 시 시그니처(인자·반환형) 일치 여부 컴파일러가 체크
  - const: 이 메서드가 객체 상태를 변경하지 않음을 보장
  - [[nodiscard]]: 반환값을 반드시 사용하라는 경고 표시

```cpp
private:
  std::unique_ptr<franka_semantic_components::FrankaCartesianPoseInterface> franka_cartesian_pose_;
  Eigen::Quaterniond orientation_;
  Eigen::Vector3d position_;
  const bool k_elbow_activated_{false};
  bool initialization_flag_{true};

  double elapsed_time_{0.0};
  double initial_robot_time_{0.0};
  double robot_time_{0.0};
  std::string robot_description_;
  std::string arm_id_;
```
`private:` 에 해당하는 것은 클래스 내부에서만 접근·수정 가능한 함수나 메서드, 변수를 나열한다.


### cartesian_orientation_example_controller.cpp (1)
```
#include <franka_example_controllers/cartesian_orientation_example_controller.hpp>
#include <franka_example_controllers/default_robot_behavior_utils.hpp>

#include <cassert>
#include <cmath>
#include <exception>
#include <string>

namespace franka_example_controllers {
```

cpp의 `namespace`의 이름은 hpp의 namespace의 이름과 동일해야 한다. 컴파일 또는 링크 과정에서 정의된 함수나 클래스로 인식되기 위해.
실제로 위 cpp코드에서 적용된 해더파일 `<franka_example_controllers/cartesian_orientation_example_controller.hpp>`의 namespace도 
`franka_example_controllers`인것을 알수있다.

`#include <franka_example_controllers/default_robot_behavior_utils.hpp>`는 namespace 이름이 다른데 왜그럴까?

**사실 namespace를 꼭 사용하지는 않아도 된다.**

위 hpp코드는 기본 충돌동작 설정코드이다. 이것은 실제 cpp 코드 상에서 아래와 같이 구현이 되고 있다. 또는 namespace로 묶을 수도 있다.
```cpp
  auto request = DefaultRobotBehavior::getDefaultCollisionBehaviorRequest();

  namespace DefaultRobotBehavior{
...
  auto request = getDefaultCollisionBehaviorRequest();
}
```

**`using`의 구체적인 사용법**

C++에서 `using`은 크게 **별칭(alias)** 과 **선언(declaration)/지시자(directive)** 두 가지 용도로 쓰입니다.  

1. 타입·심볼 별칭(alias)

```cpp
using NewName = Existing::Very::Long::Name;
```
- Existing::Very::Long::Name 이라는 타입을 NewName 이라고 짧게 쓰겠다는 의미

2. using 지시자(using directive)
```cpp
// 네임스페이스 전체를 현재 스코프로 끌어들이는 경우
using namespace DefaultRobotBehavior;
getDefaultCollisionBehaviorRequest();  // DefaultRobotBehavior:: 없이 호출
```
- DefaultRobotBehavior 의 모든 함수와 변수를 namespace없이 사용할 수 있게 함

### cartesian_orientation_example_controller.cpp (2)
```cpp
controller_interface::InterfaceConfiguration
CartesianOrientationExampleController::command_interface_configuration() const {
  controller_interface::InterfaceConfiguration config;
  config.type = controller_interface::interface_configuration_type::INDIVIDUAL;
  config.names = franka_cartesian_pose_->get_command_interface_names();

  return config;
}

controller_interface::InterfaceConfiguration
CartesianOrientationExampleController::state_interface_configuration() const {
  controller_interface::InterfaceConfiguration config;
  config.type = controller_interface::interface_configuration_type::INDIVIDUAL;
  config.names = franka_cartesian_pose_->get_state_interface_names();

  config.names.push_back(arm_id_ + "/robot_time");
  return config;
}
```

- `controller_interface::InterfaceConfiguration` 은 리턴 타입(return type) 입니다.

  ROS 2의 controller_interface 패키지에서 제공하는 구조체(struct) 로, type 필드 (어떤 방식으로 인터페이스를 고를지) names 필드 (인터페이스 이름 목록) 를 담고 있습니다.

- `CartesianOrientationExampleController::`
  이 함수가 CartesianOrientationExampleController 클래스에 속해 있다”를 나타냅니다.

- `const` : 클래스 내부 상태(멤버 변수)를 변경하지 않도록 하는 메서드 입니다.

- `  controller_interface::InterfaceConfiguration config;`
  config라는 이름의 InterfaceConfiguration 구조체 변수를 스택에 만듭니다.
  C++에서는 이처럼 구조체나 클래스를 선언만 하면, 내부 필드들은 자동으로 기본값(빈 문자열 리스트 등)으로 초기화됩니다.

- `config.names = franka_cartesian_pose_->get_command_interface_names();`
  names는 std::vector<std::string> 타입입니다(문자열 목록). 
  franka_cartesian_pose_는 Cartesian Pose 제어를 담당하는 객체로, 그 객체가 “내가 지원하는 명령 인터페이스 이름들”을 알아서 모아 줍니다.
  이때 franka_cartesian_pose_의 내부 함수 get_command_interface_names() 를 실행한 결과를 config.names 저장합니다.

- `return config`
  완성된 config 구조체를 ROS 2 컨트롤러 매니저에게 돌려줍니다.

- **`->**
  - `ptr->member ≡ (*ptr).member` 으로, 스마트 포인터 라고 불립니다.
  - `franka_cartesian_pose_->get_command_interface_names();`에서는, franka_cartesian_pose_의 함수 get_command_interface_names()를 실행합니다.


### cartesian_orientation_example_controller.cpp (3)


### cartesian_orientation_example_controller.cpp (4)
### cartesian_orientation_example_controller.cpp (5)
### cartesian_orientation_example_controller.cpp (6)


## CMakeLists.txt


## franka_example_controllers.xml

## package.xml