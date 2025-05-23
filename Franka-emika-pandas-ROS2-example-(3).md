이 문서는 아래의 코드를 기반으로 ROS2 파일의 code를 살펴봅니다.

[1] https://github.com/frankaemika/franka_ros2

패키지에 대한 설명은 아래의 사이트를 참고해주세요.

[2] https://frankaemika.github.io/docs/franka_ros2.html

# 확인할 패키지
Cartesian Orientation Example 의 전반적인 동작을 살펴보고자 다음 2가지 패키지에 대해 정리 해보겠습니다.

본 문서에서는 cpp,hpp,launch 파일에 대한 부분을 작성하였습니다.
```
franka_bringup/
├── config/                         --> (.yaml)
├── launch/
├── CMakeLists.txt
└── package.xml
```

```
franka_example_controllers/
├── .vscode/
├── include/                        --> (.hpp)
├── src/                            --> (.cpp)
├── CMakeLists.txt
├── franka_example_controllers.xml
└── package.xml
```

> 1. `franka_bringup` 패키지의 `cartesian_orientation_example_controller.launch.py` 실행 시
> 2. `franka_example_controllers` 패키지의 `cartesian_orientation_example_controller.cpp`를 기반으로 (package.xml+CMakeLists 적용되어 빌드)`.so`파일 생성되고
> 3. pluginlib 라이브러리가 (plugin.xml 정보를 기반으로) `.so`를 메모리에 올리고, 내부에 등록된 생성 함수를 찾아 객체를 만들어 준다.
> 4. controller_manager는 pluginlib이 만든 객체(인스턴스)를 받아서 라이프사이클 콜백을 호출하며 제어하게 된다.


## 1-1) `vscode.`
이 폴더는 **VS Code를 편리하게 쓰기 위한 IDE(Visual Studio Code) 설정**으로, 워크스페이스를 열면,  VS Code Python/C++ 확장, CMake Tools 확장, Dev Container 확장 등에 의해서 자동으로 생성된다.

위 폴더에는 c_cpp_properties.json 및 setting.json이 존재한다.
- JSON 파일이란 : 시스템 간의 데이터 전송 시 정해진 규칙 또는 포맷이 정의된 파일 형식중 하나이다.(xml, yaml도 있음)
  - YAML 모델이 JSON 보다 좀 더 복잡하기 때문에 파싱하고 생성하는데 YAML이 더 느리다.
    - 출처: [https://inpa.tistory.com/entry/YAML-📚-yaml-개념-문법-이해하기-💯-총정리](https://inpa.tistory.com/entry/YAML-%F0%9F%93%9A-yaml-%EA%B0%9C%EB%85%90-%EB%AC%B8%EB%B2%95-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0-%F0%9F%92%AF-%EC%B4%9D%EC%A0%95%EB%A6%AC) [Inpa Dev 👨‍💻:티스토리]

### `c_cpp_properties.json`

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
        
        "/usr/include/**"
      ],
      "compilerPath": "/usr/bin/gcc",
      "intelliSenseMode": "gcc-x64",
      "cStandard": "gnu11",
      "cppStandard": "c++14"
    }
  ],
  "version": 4
}

```

### `setting.json`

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


# `cartesian_orientation_example_controller.hpp`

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


## hpp 코드분석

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
  - `command_interface_configuration()` : “어떤 명령 포트(인터페이스)를 사용할지”를 반환
  - `state_interface_configuration()` : “어떤 상태 포트(인터페이스)를 읽어올지”를 반환
  - `update(time, period)` : 매 컨트롤 사이클마다 호출 → 실제 제어 알고리즘 수행
  - 라이프사이클 콜백 : 노드 상태 전이(`init()` → `configure()` → `activate()` → `deactivate()`) 시 리소스 할당·정리
    - 위 함수들(`command_interface_configuration()` 부터 `deactivate()`)은 모두 cpp 파일에 정의되어있다.

- C++ 키워드
  - override: 부모 메서드 재정의 시 시그니처(인자·반환형) 일치 여부 컴파일러가 체크
  - const: 이 메서드가 객체 상태를 변경하지 않음을 보장
  - [[nodiscard]]: 반환값을 **반드시 사용**하라는 경고 표시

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


# `cartesian_orientation_example_controller.cpp`
## 해더파일, namespace
```cpp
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

## `command_interface_configuration()` 및 `state_interface_configuration()` 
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

  - `controller_interface::InterfaceConfiguration`는 타입을 나타내는건 알겠는데 왜 함수정의 앞에서 이러한 타입을 명시하는 건가??
  
  

- `CartesianOrientationExampleController::`
  이 함수가 CartesianOrientationExampleController 클래스에 속해 있다”를 나타냅니다.

- `const` : '읽기전용' 함수를 표현합니다. 클래스 내부 상태(멤버 변수)를 변경하지 않도록 하는 메서드 입니다. 즉, 함수 내부의 상태들을 읽기만 하고 수정은 하지 않습니다.

- `  controller_interface::InterfaceConfiguration config;`
  `controller_interface::InterfaceConfiguration` 타입을 가지는 config라는 이름의 InterfaceConfiguration 구조체 지역 변수(local variable)를 스택에 만듭니다.
  C++에서는 이처럼 구조체나 클래스를 선언만 하면, 내부 필드들은 자동으로 기본값(빈 문자열 리스트 등)으로 초기화됩니다.


- `config.names = franka_cartesian_pose_->get_command_interface_names();`
  제어할 인터페이스의 이름을 불러오기 위한 코드 입니다.
  franka_cartesian_pose_ 포인터가 가지고 있는 함수인 get_command_interface_names()를 실행한 결과를 config.names 에 저장합니다.

  여기서 config는 함수안에서 쓰는 임시 변수 입니다.

- `franka_cartesian_pose_->get_state_interface_names();`
  제어기에서 읽을 상태 인터페이스의 이름을 불러오기 위한 코드입니다.

- `config.names.push_back(arm_id_ + "/robot_time");`
  state 에서는 내부에서 시간계산을 위하여 추가된 인터페이스 입니다.
  - `push_back` 은 C++의 표준 컨테이너 std::vector 가 제공하는 멤버 함수입니다. : config.names 의 문자열 끝에 함수안의 내용을 붙여넣기 합니다.


- `return config`
  완성된 config 구조체를 ROS 2 컨트롤러 매니저에게 돌려줍니다.

- **`->**
  - `ptr->member ≡ (*ptr).member` 으로, 스마트 포인터 라고 불립니다.
  - `franka_cartesian_pose_->get_command_interface_names();`에서는, franka_cartesian_pose_의 함수 get_command_interface_names()를 실행합니다.


## `update()`
```cpp
controller_interface::return_type CartesianOrientationExampleController::update(
    const rclcpp::Time& /*time*/,
    const rclcpp::Duration& /*period*/) {
  if (initialization_flag_) {
    std::tie(orientation_, position_) =
        franka_cartesian_pose_->getCurrentOrientationAndTranslation();
    initial_robot_time_ = state_interfaces_.back().get_value();
    elapsed_time_ = 0.0;

    initialization_flag_ = false;
  } else {
    robot_time_ = state_interfaces_.back().get_value();
    elapsed_time_ = robot_time_ - initial_robot_time_;
  }
```
- `controller_interface::return_type`
이 함수가 반환하는 타입. 성공이면 OK, 실패면 ERROR 등을 리턴하도록 정의된 열거형(enum)입니다. `패키지이름::반환타입`

- `CartesianOrientationExampleController::update`
클래스 멤버 함수 update() 의 구현부 시작. `패키지이름::함수이름`

- const rclcpp::Time& , const rclcpp::Duration&
update 함수 안에는 이 두가지 code만 존재하는데, 호출 시점에 두가지 정보를 받아오기 위함입니다.

  - & 기호가 들어간 이유? : 

  - rclcpp : 

- ` if (initialization_flag_) {` : 첫 호출(또는 재활성화)여부를 판단합니다.
  - franka_cartesian_pose_ 객체에서 현재 회전(orientation_) 과 병진(position_) 정보를 튜플로 꺼내 멤버 변수 orientation_, position_ 에 저장.
  - std::tie(a,b)=… 는 튜플 언패킹(unpack) 문법

  - initial_robot_time_ = state_interfaces_.back().get_value();
  state_interfaces_ 벡터의 마지막 요소(/robot_time) 값을 꺼내 initial_robot_time_ 에 저장 → 시간 기준점 설정
   `elapsed_time_ = 0.0;` 으로 경과 시간(elapsed_time_) 을 0으로 초기화 합니다.

  - `initialization_flag_ = false;` : 이 블록은 한 번만 실행하도록, 플래그 끄기







```cpp
  double angle = M_PI / 8 * (1 - std::cos(M_PI / 5.0 * elapsed_time_));

  Eigen::Quaterniond new_orientation;
  Eigen::Vector3d new_position;

  new_position = position_;
  new_orientation = orientation_;

  new_orientation = Eigen::AngleAxisd(angle, Eigen::Vector3d::UnitX()) * new_orientation;
```



```cpp
  if (franka_cartesian_pose_->setCommand(new_orientation, new_position)) {
    return controller_interface::return_type::OK;
  } else {
    RCLCPP_FATAL(get_node()->get_logger(),
                 "Set command failed. Did you activate the elbow command interface?");
    return controller_interface::return_type::ERROR;
  }
}
```


## `on_init()`
## `on_configure()`
## `on_activate()`

## `on_deactivate()`

