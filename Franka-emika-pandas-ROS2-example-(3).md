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


## `vscode.`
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
## `#include, namespace`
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

## `command_interface_configuration()`
**command를 보낼 때, 어떤 인터페이스를 쓸 것인지 정의하는 함수**
```cpp
controller_interface::InterfaceConfiguration
CartesianOrientationExampleController::command_interface_configuration() const {
  controller_interface::InterfaceConfiguration config;
  config.type = controller_interface::interface_configuration_type::INDIVIDUAL;
  config.names = franka_cartesian_pose_->get_command_interface_names();

  return config;
}
```

```cpp
controller_interface::InterfaceConfiguration
```
  - 함수의 리턴 타입(return type)을 의미합니다.
  - ROS 2의 controller_interface 패키지에서 제공하는 구조체(struct) 로, type 필드 (어떤 방식으로 인터페이스를 고를지) names 필드 (인터페이스 이름 목록) 를 담고 있습니다.

```cpp
`CartesianOrientationExampleController::command_interface_configuration() const {`
```
  - 이 함수가 CartesianOrientationExampleController 클래스에 속해 있음을 나타냅니다.
  - `const` : 클래스 내부 상태(멤버 변수)를 변경하지 않도록 하는 메서드 입니다. 즉, 함수 내부의 상태들을 읽기만 하고 수정은 하지 않습니다.

```cpp
controller_interface::InterfaceConfiguration config;
```
  - config는 함수안에서 쓰는 임시 변수를 생성합니다.
  - `controller_interface::InterfaceConfiguration` 타입을 가지는 config라는 이름의 InterfaceConfiguration 구조체 지역 변수(local variable)를 스택에 만듭니다.
  - C++에서는 이처럼 구조체나 클래스를 선언만 하면, 내부 필드들은 자동으로 기본값(빈 문자열 리스트 등)으로 초기화됩니다.

```cpp
config.names = franka_cartesian_pose_->get_command_interface_names();
```
  - **제어할 인터페이스의 이름을 불러오기** 위한 코드 입니다.
  - franka_cartesian_pose_ 포인터가 가지고 있는 함수인 get_command_interface_names()를 실행한 결과를 config.names 에 저장합니다.
  - **`->** : `ptr->member ≡ (*ptr).member` 으로, 스마트 포인터 라고 불립니다.


```cpp
franka_cartesian_pose_->get_state_interface_names();
```
  - 제어기에서 읽을 상태 인터페이스의 이름을 불러오기 위한 코드입니다.


```cpp
return config
```
  - 완성된 config 구조체를 ROS 2 컨트롤러 매니저에게 돌려줍니다.


## `state_interface_configuration()` 
**state를 읽어올 때, 어떤 인터페이스를 쓸 것인지 정의하는 함수**
```cpp
controller_interface::InterfaceConfiguration
CartesianOrientationExampleController::state_interface_configuration() const {
  controller_interface::InterfaceConfiguration config;
  config.type = controller_interface::interface_configuration_type::INDIVIDUAL;
  config.names = franka_cartesian_pose_->get_state_interface_names();

  config.names.push_back(arm_id_ + "/robot_time");
  return config;
}
```

```cpp
config.names.push_back(arm_id_ + "/robot_time");
```
  - state 에서는 내부에서 시간계산을 위하여 추가된 인터페이스 입니다.
  - `push_back` 은 C++의 표준 컨테이너 std::vector 가 제공하는 멤버 함수입니다. : config.names 의 문자열 끝에 함수안의 내용을 붙여넣기 합니다.



## `update()`
**update 함수는 매 제어 주기마다 호출되어 제어 로직을 수행합니다. 초기화, 시간 관리, 궤적 계산, 명령 쓰기를 담당하며, ROS 2 컨트롤러 매니저에 “내가 준비됐어요!” 신호를 보냅니다.**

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

```cpp
controller_interface::return_type
```
 함수의 return 타입으로, 성공이면 OK, 실패면 ERROR 등을 리턴하도록 정의된 열거형(enum)입니다. `패키지이름::반환타입`

```cpp
CartesianOrientationExampleController::update
```
- 클래스 멤버 함수 update() 의 구현부 시작. `패키지이름::함수이름`

```cpp
    const rclcpp::Time& /*time*/,
    const rclcpp::Duration& /*period*/)
```
- ros2 컨트롤러가 호출하는 시점에 위 두가지 인자를 넘기기 위한 정의입니다.
- 만약 `const rclcpp::Time& time` 과 같이 쓰였다면, const rclcpp::Time를 time으로 부르겠다는 의미 입니다. 이것은 변수를 선언하는 방식과는 다릅니다.
  - `const T& time` : “원본 객체를 가리키는 읽기 전용 별명”
  - `const T time` : “함수 안에서만 쓰이는 복사본”

- `rclcpp` : ROS 2 (Robot Operating System 2)의 C++ 클라이언트 라이브러리(ROS Client Library for C++) 네임스페이스입니다.

패키지 이름도 rclcpp 이며, 노드 생성, 파라미터, 로거, 시각화, 콜백 그룹, 그리고 시간/타이머 기능 등을 제공합니다.



```cpp
  if (initialization_flag_) {
    std::tie(orientation_, position_) =
        franka_cartesian_pose_->getCurrentOrientationAndTranslation();
    initial_robot_time_ = state_interfaces_.back().get_value();
    elapsed_time_ = 0.0;

    initialization_flag_ = false;
  }
```

- `if (initialization_flag_)`에 의해 첫 호출(또는 재활성화)인 경우에만 실행됩니다.

- franka_cartesian_pose_ 객체에서 현재 회전(orientation_) 과 병진(position_) 정보를 튜플로 꺼내 멤버 변수 orientation_, position_ 에 저장.
  - std::tie(a,b)=… 는 튜플 언패킹(unpack) 문법

- `state_interfaces_.back().get_value()` : state_inferface에서 `.back()`으로 마지막 값(/robot_time)을 지목하고 `.get_value()` 로 읽어옵니다. 이것을initial_robot_time_ 에 저장 → 시간 기준점 설정

- `elapsed_time_ = 0.0;` : 경과시간을 초기화 합니다.

```cpp
else {
    robot_time_ = state_interfaces_.back().get_value();
    elapsed_time_ = robot_time_ - initial_robot_time_;
  }
```
맨 처음 또는 재활성화 된것이 아니라면 위 코드가 실행됩니다.

이 cpp 코드의 경우 실제 로봇동작에서만 적용되기 때문에 elapsed_time_(경과시간)계산 시 실제 로봇의 현재시간(robot_time_)과 초기시간이 적용됩니다.

만약 시뮬레이터에서 적용되는 코드인 경우에는 이부분이 다른 것을 확인가능합니다.

```cpp
  double angle = M_PI / 8 * (1 - std::cos(M_PI / 5.0 * elapsed_time_));

  Eigen::Quaterniond new_orientation;
  Eigen::Vector3d new_position;

  new_position = position_;
  new_orientation = orientation_;

  new_orientation = Eigen::AngleAxisd(angle, Eigen::Vector3d::UnitX()) * new_orientation;
```
회전각도를 계산하는 역할을 합니다.

- `M_PI`는 <cmath> 헤더에 정의된 매크로로, π(파이) 상수(≈3.14159…)를 나타냅니다. 
- 위와 같은 각도 계산 방법은 토크 피크를 줄여 한 주기마다 생길 수 있는 불연속을 방지합니다. (문서 하단에 추가작성)

- `Eigen::Quaterniond` 는 3D 회전을 나타내는 쿼터니언 타입(더블 정밀도)

- `Eigen::Vector3d` 는 x,y,z 3축 위치를 담는 실수 벡터 타입

- `Eigen::AngleAxisd(angle, UnitX())` 로 X축을 기준으로 angle 만큼 회전하는 쿼터니언을 만들고
앞에서 복사한 new_orientation 에 곱해(합성) 최종 회전 명령을 생성합니다.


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
명령 전송 및 결과 처리 부분입니다.
setCommand(...) 에 “새 회전 + 새 위치”를 넘겨 실제 로봇(또는 시뮬레이터)에 명령을 건네고,

성공하면 OK 를, 실패하면 치명적 로그를 찍고 ERROR 를 반환해 컨트롤러 매니저에 알립니다.


## `on_init()`
내부 객체를 할당합니다.
```cpp
CallbackReturn CartesianOrientationExampleController::on_init() {
  franka_cartesian_pose_ =
      std::make_unique<franka_semantic_components::FrankaCartesianPoseInterface>(
          franka_semantic_components::FrankaCartesianPoseInterface(k_elbow_activated_));

  return CallbackReturn::SUCCESS;
}
```
- `CallbackReturn` : rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface 에 정의된 on_init 함수의 반환형으로,
SUCCESS 또는 ERROR 값을 돌려 줘서 다음 단계로 진행할지 여부를 결정합니다.

- `franka_cartesian_pose_ = ...` : 힙(heap)에 할당된 FrankaCartesianPoseInterface 객체를 가리키며, 소멸 시 자동으로 delete 됩니다.
  - `std::make_unique<…>(…)` : C++ 표준 스마트 포인터인 std::unique_ptr 를 생성하는 팩토리 함수.

- `return CallbackReturn::SUCCESS;` : 초기화가 문제 없이 끝났음을 프레임워크에 알립니다.


## `on_configure()`
충돌 설정 서비스 호출 + URDF 파라미터 읽고 로봇 ID 추출

```cpp
CallbackReturn CartesianOrientationExampleController::on_configure(
    const rclcpp_lifecycle::State& /*previous_state*/) {
  auto client = get_node()->create_client<franka_msgs::srv::SetFullCollisionBehavior>(
      "service_server/set_full_collision_behavior");
  auto request = DefaultRobotBehavior::getDefaultCollisionBehaviorRequest();

  auto future_result = client->async_send_request(request);
  future_result.wait_for(robot_utils::time_out);
  auto success = future_result.get();
```
- 서비스 클라이언트 생성 : 템플릿 인자로 서비스 타입(SetFullCollisionBehavior)을 주고, 노드 이름공간 아래 "service_server/set_full_collision_behavior" 엔드포인트에 연결할 클라이언트를 만듭니다. 

- 요청 메시지 생성 : DefaultRobotBehavior 헬퍼 클래스에 정의된 정적 함수로, 기본 충돌 동작 설정 요청 객체를 채워서 돌려받습니다.

- 비동기 호출 & 대기 : async_send_request() 로 비동기 요청을 보내고,
future.wait_for(duration) 로 정해진 시간(robot_utils::time_out)만큼만 블록 대기 → 결과를 가져옵니다.
success 가 true/false 로 응답.

```cpp
  if (!success) {
    RCLCPP_FATAL(get_node()->get_logger(), "Failed to set default collision behavior.");
    return CallbackReturn::ERROR;
  } else {
    RCLCPP_INFO(get_node()->get_logger(), "Default collision behavior set.");
  }
```

- 로그 및 오류 처리 : RCLCPP_FATAL / RCLCPP_INFO 매크로로 치명적 또는 정보 레벨 로그 출력
실패 시 ERROR 를 리턴해 configure 단계 중단

```cpp
  auto parameters_client =
      std::make_shared<rclcpp::AsyncParametersClient>(get_node(), "/robot_state_publisher");
  parameters_client->wait_for_service();

  auto future = parameters_client->get_parameters({"robot_description"});
  auto result = future.get();
```
- 파라미터 클라이언트로 URDF 읽기 :
/robot_state_publisher 노드에 있는 robot_description 파라미터를 비동기 요청 후 동기 대기
결과는 std::vector<rclcpp::Parameter> 형태

```cpp
  if (!result.empty()) {
    robot_description_ = result[0].value_to_string();
  } else {
    RCLCPP_ERROR(get_node()->get_logger(), "Failed to get robot_description parameter.");
  }
```

- 파라미터 저장 : robot_description_ 멤버 변수(문자열)에 URDF XML을 복사

```cpp
  arm_id_ = robot_utils::getRobotNameFromDescription(
      robot_description_, get_node()->get_logger());
  return CallbackReturn::SUCCESS;
}
```

- 로봇 이름 추출 : URDF에서 “panda” 등 로봇 식별자를 뽑아 arm_id_ 에 저장

- 리턴 : configure 단계가 완료되었음을 알림


## `on_activate()`
초기화 플래그 세팅 + 인터페이스 연결
```cpp
CallbackReturn CartesianOrientationExampleController::on_activate(
    const rclcpp_lifecycle::State& /*previous_state*/) {
  initialization_flag_ = true;
  elapsed_time_ = 0.0;

  franka_cartesian_pose_->assign_loaned_command_interfaces(command_interfaces_);
  franka_cartesian_pose_->assign_loaned_state_interfaces(state_interfaces_);

  return CallbackReturn::SUCCESS;
}
```
- 활성화 직전 초기화 : 
`update()` 의 초기화 블록이 다시 실행되도록 `initialization_flag_ = true`
경과 시간 누적을 위해 `elapsed_time_ 0`으로 리셋

- loaned interface 연결

컨트롤러 매니저가 라이프사이클 매니저로부터 빌려준 `command_interfaces_` (쓰기), `state_interfaces_` (읽기) 벡터를

`FrankaCartesianPoseInterface` 객체에 넘겨주어 내부에서 사용 가능하도록 설정

## `on_deactivate()`
인터페이스 반납


인터페이스 반납
```cpp
controller_interface::CallbackReturn CartesianOrientationExampleController::on_deactivate(
    const rclcpp_lifecycle::State& /*previous_state*/) {
  franka_cartesian_pose_->release_interfaces();
  return CallbackReturn::SUCCESS;
}
```
`assign_loaned_*_interfaces()` 로 연결했던 모든 커맨드·상태 인터페이스를 해제하고 컨트롤러 매니저에 다시 돌려줍니다.


## plugin macro

```cpp
#include "pluginlib/class_list_macros.hpp"
// NOLINTNEXTLINE
PLUGINLIB_EXPORT_CLASS(franka_example_controllers::CartesianOrientationExampleController,
                       controller_interface::ControllerInterface)
```
- #include "pluginlib/class_list_macros.hpp"
: pluginlib 패키지(라이브러리)에 들어 있는 헤더입니다.
ROS 2 에서 “C++ 클래스(컨트롤러, 드라이버, 노드 등)를 .so 라이브러리로 빌드한 뒤, 런타임에 이름(문자열)만으로 불러 쓸 수 있게” 해 주는 pluginlib 기능을 제공합니다.

PLUGINLIB_EXPORT_CLASS 를 비롯한 여러 매크로와,
클래스 로더가 올바로 동작하기 위해 필요한 등록 코드 템플릿(추가 메타데이터)을 담고 있습니다.

- PLUGINLIB_EXPORT_CLASS(A, B)
→ A 클래스를 B 인터페이스 기반의 플러그인으로 런타임에 등록·노출해 주는 매크로