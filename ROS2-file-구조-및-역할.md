이 문서는 아래의 코드를 기반으로 ROS2 파일의 역할/구조를 설명합니다.

https://github.com/frankaemika/franka_ros2

<img src="https://github.com/user-attachments/assets/c4a9ae91-7fe5-4618-835f-b22291bad876" width = "200" height = "500">
<img src = "https://github.com/user-attachments/assets/b4764d77-73f9-47cd-97ac-bd5974e938d1" width = "200" height = "500">

## 1) franka_example_controllers
```
franka_example_controllers/
├── .vscode/
├── include/
├── src/
├── CMakeLists.txt
├── franka_example_controllers.xml
└── package.xml
```

### 1-1) vscode.
이 폴더는 **VS Code를 편리하게 쓰기 위한 IDE(Visual Studio Code) 설정**으로, 워크스페이스를 열면,  VS Code Python/C++ 확장, CMake Tools 확장, Dev Container 확장 등에 의해서 자동으로 생성된다.

위 폴더에는 c_cpp_properties.json 및 setting.json이 존재한다.
- JSON 파일이란 : 시스템 간의 데이터 전송 시 정해진 규칙 또는 포맷이 정의된 파일 형식중 하나이다.(xml, yaml도 있음)
  - YAML 모델이 JSON 보다 좀 더 복잡하기 때문에 파싱하고 생성하는데 YAML이 더 느리다.
    - 출처: [https://inpa.tistory.com/entry/YAML-📚-yaml-개념-문법-이해하기-💯-총정리](https://inpa.tistory.com/entry/YAML-%F0%9F%93%9A-yaml-%EA%B0%9C%EB%85%90-%EB%AC%B8%EB%B2%95-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0-%F0%9F%92%AF-%EC%B4%9D%EC%A0%95%EB%A6%AC) [Inpa Dev 👨‍💻:티스토리]

**c_cpp_properties.json**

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

**setting.json**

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


### 1-2) /include(.hpp), /src(.cpp)
**cartesian_orientation_example_controller.hpp**

<img src = "https://github.com/user-attachments/assets/f8af1742-ad6e-46aa-bd76-f10611ad5270" width = "600" height = "600">

```cpp
#pragma once
```

위 코드는 해더가 중복되는 것을 방지한다.

```cpp
using CallbackReturn = rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn; 
```
using 을 쓰면 alias와 같이 타입에 대해 별칭을 붙일 수 있다. 
`rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn`는 Type을 뜻한다.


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

### `std::` 의 역할

**네임스페이스(namespace) 지정자**  
   - C++ 표준 라이브러리의 모든 식별자(함수·클래스·상수 등)는 **`std`**라는 네임스페이스 안에 들어 있습니다.  
   - `std::`를 붙인다는 건 “표준 라이브러리(`std`) 안의 ○○를 쓰겠다”는 의미입니다.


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


**cartesian_orientation_example_controller.cpp**




### CMakeLists.txt

### franka_example_controllers.xml

### package.xml