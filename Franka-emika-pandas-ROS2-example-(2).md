이 문서는 아래의 코드를 기반으로 ROS2 파일의 code를 살펴봅니다.

[1] https://github.com/frankaemika/franka_ros2

패키지에 대한 설명은 아래의 사이트를 참고해주세요.

[2] https://frankaemika.github.io/docs/franka_ros2.html

Cmake 참고사이트

[3] https://cgold.readthedocs.io/en/latest/overview/cmake-can.html

[4] https://gist.github.com/dongbum/d1d49e38a20f9cf52ea39f9ce2702160

# 확인할 패키지
Cartesian Orientation Example 의 전반적인 동작을 살펴보고자 다음의 2가지 패키지에 대해 정리해보겠습니다.

본 문서에서는 패키지 파일인 CMakeLists.txt 및 xml 파일에 대한 부분을 작성하였습니다.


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

# CMakeLists.txt
예시 코드에서 등장하는 Cmake 파일의 구조는 다음과 같습니다.

```markdown
1. 최소 CMake 버전 & 프로젝트 선언           `cmake_minimum_required()` `project()`
2. (옵션) C++ 표준 & 컴파일 옵션설정         `set(CMAKE_CXX_STANDARD 17)`
3. 의존 패키지 정의                        `find_package(ament_cmake REQUIRED) ...`
4. 빌드설정
  4-1. cpp 파일 등록                     `add_library()`
  4-2. hpp 검색경로(include 폴더) 설정     `target_include_directories(${PROJECT_NAME}`
5. 링크 (또는 의존성) 지정                  `ament_target_dependencies()`
6. (옵션) pluginlib 등록                 `pluginlib_export_plugin_description_file()`
7. 디렉토리 복사 규칙 작성                  `install(...)`
8. (옵션) 빌드-테스트 설정                 `if(BUILD_TESTING)`
9. Export 매크로 작성                    `ament_export_`
10. 패키지 등록                           `ament_package()`
```


## `franka_bringup/CMakeLists.txt`
```cmake
# 1. 최소 CMake 버전 선언
cmake_minimum_required(VERSION 3.5)                                                            
```
- CMake 자체의 최소 버전을 3.5로 지정하여 이후에 사용하는 CMake 명령어와 매크로(project(), find_package() 등)가 이 버전 이상에서만 동작하도록 보장합니다.
- CMakeLists.txt의 가장 첫 줄이어야 하며, 이보다 낮은 버전의 CMake를 쓰면 “버전이 낮다”는 에러가 발생합니다.

```cmake
# 1. 프로젝트 이름 선언
project(franka_bringup)                                         
```
- CMake 프로젝트(패키지)의 이름을 franka_bringup으로 설정합니다.
- ${PROJECT_NAME} 변수를 이 이름으로 사용할 수 있게 해 주며, 나중에 생성되는 메타데이터(package.xml과 연동)에도 반영됩니다.

```cmake
# 2. (옵션) C++ 표준 & 컴파일 옵션설정
option(CHECK_TIDY "Enable clang-tidy checks" OFF)              #    clang-tidy 정적 분석 토글
option(CMAKE_EXPORT_COMPILE_COMMANDS "Enable compile commands export" OFF)  # 컴파일 명령 JSON 출력 토글
```

- `option(<이름> <설명> <기본값>)` 형식으로 쓰이며, CMake 캐시에 ON/OFF 토글형 변수를 정의합니다.
- 옵션의 의미
  - `CHECK_TIDY` : CMake가 clang-tidy(LLVM/Clang 기반의 정적 분석 도구) 검사를 실행할지 여부를 결정한다.
    - clang-tidy 검사는 잠재적 버그(널 포인터 역참조, 메모리 누수, 스타일 위반 등)를 컴파일 단계에서 사전 탐지하는 역할을 한다.
  - `CMAKE_EXPORT_COMPILE_COMMANDS` : 컴파일 명령어를 compile_commands.json으로 내보낼지 여부를 결정한다.
    - 이 옵션을 ON으로 설정 시 빌드 디렉터리(예: build/franka_bringup/) 안에 compile_commands.json 파일을 생성합니다.
    - 이 파일은 “각 소스 파일을 컴파일할 때 사용된 정확한 컴파일러 명령어” 목록을 JSON 형식으로 담고 있으며 clangd, clang-tidy, cquery 등이 compile_commands.json을 읽어 실제 빌드 환경과 동일한 설정으로 분석 가능하도록 합니다.

```cmake
# 3. 의존 패키지 정의
find_package(ament_cmake REQUIRED)                           
```
- `find_package()`: 빌드에 필요한 라이브러리·헤더·CMake 모듈을 탐색하여 경로와 설정을 불러옵니다. (ROS 2의 기본 빌드 시스템인 Ament을 불러옴)
- `ament_package()`, `ament_target_dependencies()` 같은 Ament 전용 매크로를 사용하려면 반드시 먼저 호출해야 합니다.
- `REQUIRED` 키워드를 붙이면, Ament이 없을 때 즉시 에러로 중단됩니다.


```cmake
# 7. 디렉토리 복사규칙 작성
install(
  DIRECTORY config launch                                      #    복사할 디렉터리들
  DESTINATION share/${PROJECT_NAME}                            #    복사 위치: share/franka_bringup
)
```
- `install(DIRECTORY …)`는 원본 폴더 구조 그대로를 `install/.../share/<패키지명>/` 위치로 복사합니다.
- 이를 통해 ROS 2 런타임(런치, 파라미터 서버, URDF 로더 등)이 패키지 내부의 설정·런치 파일을 일관된 위치에서 찾도록 보장합니다.
- 위 코드의 경우 지정한 폴더를 복붙하는 역할을 하지만, Target 빌드 후 실행파일이나 라이브러리를 복붙하기도 합니다.(다음 파일 참고)

```cmake
# 8. (옵션) 빌드-테스트 설정
if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)                       #    ament_lint_auto 로드
  ament_lint_auto_find_test_dependencies()                     #    스타일/포맷 검사 의존 자동 설정
endif()
```
- colcon build 또는 colcon test 시에 코드 검사(linting)용 도구를 설정합니다.
- 코드 스타일, 문법 검사, 매크로 오류 등을 자동으로 확인하여 일관된 workflow 가 실행되도록 합니다.
  - `find_package(ament_lint_auto REQUIRED)` : Ament 기반의 통합 린트 도구 모음을 불러옵니다.
  - `ament_lint_auto_find_test_dependencies()` : package.xml에 선언된 검사 도구 의존성을 자동으로 찾아 등록

```cmake
# 10. 패키지 등록
ament_package()                                               #    모든 설정을 ROS 2 빌드 시스템에 최종 등록
```
- 지금까지 설정한 설치 규칙, 의존성 정보, Export 매크로 등을 ROS 2 빌드 시스템(Ament)에 최종 등록합니다.
- 반드시 CMakeLists.txt의 마지막에 위치해야 앞서 작성한 모든 설정이 제대로 반영됩니다.

최종적으로 CmakeList 파일에 의해 colcon build --install 이후에 생성되는 install/ 디렉터리에 해당 패키지의 메타데이터와 파일이 올바르게 배치됩니다.

## `franka_example_controllers/CMakeLists.txt`
이전 파일에서 설명한 내용은 생략합니다.
```cmake
## 1. 최소 CMake 버전 & 프로젝트 선언  
cmake_minimum_required(VERSION 3.5)
project(franka_example_controllers)
```

```cmake
# 2. (옵션) C++ 표준 & 컴파일 옵션설정
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 17)
  set(CMAKE_CXX_STANDARD_REQUIRED ON)
endif()

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

option(CHECK_TIDY "Adds clang-tidy tests" OFF)
```
- `CMAKE_CXX_STANDARD`가 미리 지정되지 않았다면 C++17로 설정하고 `CMAKE_CXX_STANDARD_REQUIRED ON`을 통해 다른 버전으로 낮춰지지 않도록 강제
- GCC/Clang 컴파일러인 경우 `-Wall -Wextra -Wpedantic` 옵션을 추가하여 가능한 모든 경고를 켭니다.(경고레벨 상향)

```cmake
# 3. 의존 패키지 정의
find_package(ament_cmake REQUIRED)
find_package(ament_index_cpp REQUIRED)
find_package(controller_interface REQUIRED)
find_package(franka_msgs REQUIRED)
find_package(franka_semantic_components REQUIRED)
find_package(hardware_interface REQUIRED)
find_package(moveit_core REQUIRED)
find_package(moveit_msgs REQUIRED)
find_package(pinocchio REQUIRED)
find_package(pluginlib REQUIRED)
find_package(rclcpp REQUIRED)
find_package(rclcpp_lifecycle REQUIRED)
find_package(std_srvs REQUIRED)
find_package(Eigen3 REQUIRED)
```

```cmake
# 4-1. 빌드 할 cpp 파일 정의              
add_library(
        ${PROJECT_NAME}
        SHARED
        src/cartesian_elbow_example_controller.cpp
        src/cartesian_orientation_example_controller.cpp
        src/cartesian_pose_example_controller.cpp
        src/cartesian_velocity_example_controller.cpp
        src/elbow_example_controller.cpp
        src/gravity_compensation_example_controller.cpp
        src/gripper_example_controller.cpp
        src/joint_impedance_example_controller.cpp
        src/joint_impedance_with_ik_example_controller.cpp
        src/joint_position_example_controller.cpp
        src/joint_velocity_example_controller.cpp
        src/model_example_controller.cpp
        src/motion_generator.cpp
        src/move_to_start_example_controller.cpp)
```
- `add_library(<name> SHARED <sources>…)`
  - `<name>`: 여기서는 `${PROJECT_NAME}` 즉 franka_example_controllers
  - `SHARED`: 공유 라이브러리(.so)로 빌드
  - `<sources>` 자리에 나열된 .cpp 파일들이 컴파일되어 하나의 라이브러리로 묶임

```cmake
# 4-2. 빌드 할 hpp 파일 경로설정
target_include_directories(
        ${PROJECT_NAME}
        PUBLIC
        include
        ${EIGEN3_INCLUDE_DIRS}
)
```
- Target 인`${PROJECT_NAME}`에 대해 `PUBLIC` 옵션으로 해더파일을 빌드하고, 
- 이때 해더 파일의 경로는 `include`, `${EIGEN3_INCLUDE_DIRS}` 입니다.

  - ****Target****은 `add_library(my_lib …)` 로 생성된 라이브러리나 `add_executable(my_app …)` 로 생성된 실행 파일(노드)을 말합니다.

- CMake는 **의존성 전파**를 자동화하기 위해 세 가지 가시성(visibility) 옵션을 구분합니다.

| 키워드      | 타깃 컴파일 시 사용 | 링크 대상(downstream)에게 전파 | 주 용도                                       |
|-----------|------------------|----------------|-------------------------------------------|
| **PRIVATE**   | 예               | 아니오           | 해당 타깃 컴파일에서만  (비공개)           |
| **PUBLIC**    | 예               | 예               | 타깃 컴파일 + 타깃을 링크하는 모든 하위 타깃에 전파     |
| **INTERFACE** | 아니오            | 예               | 타깃 컴파일에는 사용하지 않고 오직 **하위 타깃**에만 전파 |

```cmake
# 5. (링크) 의존성 지정
ament_target_dependencies(
        ${PROJECT_NAME}
        controller_interface
        franka_msgs
        franka_semantic_components
        hardware_interface
        moveit_core
        moveit_msgs
        pinocchio
        pluginlib
        rclcpp
        rclcpp_lifecycle
        std_srvs
)
```
- `ament_target_dependencies(<target> <pkg_1> <pkg_2> …)`
  - find_package()로 찾은 패키지 중, 실제 컴파일·링크 단계에서 연결할 것들을 명시

```cmake
# 6. (옵션) pluginlib 등록
pluginlib_export_plugin_description_file(
  controller_interface franka_example_controllers.xml
)
```
- `franka_example_controllers.xml`의 플러그인 설명 파일을 공유 디렉터리에 설치하고, 검색 가능하도록 속성 인덱스를 설정합니다.
- 여기서 `controller_interface`는 `franka_example_controllers.xml`기반의 메타데이터에 함께 기록될 패키지 이름을 지정한 것 입니다.


```cmake
# 7. 디렉토리 복사 규칙 작성
install(
  TARGETS ${PROJECT_NAME}
    RUNTIME   DESTINATION bin
    ARCHIVE   DESTINATION lib
    LIBRARY   DESTINATION lib
)
```

- 위 `install()`는 **빌드 결과물**을 최종 설치 트리에 복사하는 역할을 합니다. ROS 2 워크플로우에서 `colcon install`을 실행하면 이 규칙에 따라 파일이 배치되고, 런타임이나 downstream 패키지가 해당 위치를 참조하게 됩니다.
- `RUNTIME`은 실행파일, `LIBRARY` 공유 라이브러리, `ARCHIVE` 정적 라이브러리이고 해당하는 파일 생성시 `DESTINATION bin` 의 경우 `install/bin/`에, `DESTINATION lib` 의 경우 `install/lib/`에 복사합니다.

```cmake
# 7. 디렉토리 복사 규칙 작성
install(
  DIRECTORY include/
  DESTINATION include
)
```
- 이전 파일에서와 마찬가지로 소스 트리 내 include/ 폴더 전체(하위 폴더·파일 포함)를 설치 트리의 install/.../include/ 폴더로 그대로 복사합니다.

```cmake
# 8. (옵션) 빌드-테스트 설정
if(BUILD_TESTING)
  # Lint / Format
  find_package(ament_cmake_clang_format REQUIRED)
  find_package(ament_cmake_cppcheck REQUIRED)
  find_package(ament_cmake_flake8 REQUIRED)
  find_package(ament_cmake_lint_cmake REQUIRED)
  find_package(ament_cmake_pep257 REQUIRED)
  find_package(ament_cmake_xmllint REQUIRED)

  ament_clang_format(CONFIG_FILE ../.clang-format src include)
  ament_cppcheck(src include)
  ament_lint_cmake(CMakeLists.txt)
  ament_flake8()
  ament_pep257()
  ament_xmllint()

  # GMock 유닛 테스트
  find_package(ament_cmake_gmock REQUIRED)
  find_package(controller_manager REQUIRED)
  find_package(ros2_control_test_assets REQUIRED)

  ament_add_gmock(${PROJECT_NAME}_test
    test/test_load_gravity_compensation_controller.cpp
  )
  target_include_directories(${PROJECT_NAME}_test PRIVATE include)
  ament_target_dependencies(${PROJECT_NAME}_test
    controller_manager ros2_control_test_assets
  )

  # ... 추가 테스트 타겟들
  if(CHECK_TIDY)
    find_package(ament_cmake_clang_tidy REQUIRED)
    ament_clang_tidy(${CMAKE_BINARY_DIR} --jobs 6)
  endif()
endif()
```

```cmake
# 9. Export 매크로 작성
ament_export_include_directories(include)
ament_export_libraries(${PROJECT_NAME})
ament_export_dependencies(
  controller_interface
  pluginlib
  rclcpp
  rclcpp_lifecycle
  hardware_interface
  moveit_core
)
```
- Export 매크로 작성  `ament_export_` : `ament_export_*` 매크로는 **다른 패키지가** 이 패키지를 `find_package()` 할 때 필요한 헤더 경로, 라이브러리, 의존성 정보를 **자동으로 제공**해 주는 역할을 합니다.
  - `ament_export_include_directories(...)`: 공개 헤더 경로 설정  
  - `ament_export_libraries(...)`: 공개 라이브러리(타깃) 설정  
  - `ament_export_dependencies(...)`: 이 패키지가 의존하는 다른 패키지들 설정

```cmake
# 10. 패키지 등록
ament_package()
```


# package.xml
package.xml은 메타데이터(이름·버전·설명·라이선스), 의존성, 빌드·런타임·테스트 설정, 빌드 타입 등을 선언하는 파일입니다.

`franka_bringup`,`franka_example_controllers` 패키지 각각에 `package.xml` 파일이 존재합니다.

`package.xml` 파일의 일반적인 구조는 다음과 같습니다.
```xml
package.xml
├─ 반드시 작성해야 함
│   ├─ <package format="…">: '패키지 포맷 버전 지정 (예: "3" → package_format3 스키마 사용)'  
│   ├─ <name>…</name>: '패키지 고유 식별자'  
│   ├─ <version>…</version>: 'Semantic Versioning 권장(예: "1.0.0")'  
│   ├─ <description>…</description>: '패키지 기능에 대한 한 줄 요약 설명'  
│   ├─ <maintainer email="…">…</maintainer>: '유지보수자 이름과 이메일 주소'  
│   └─ <license>…</license>: '오픈소스 라이선스 명시(예: Apache-2.0)'  
│
├─ 대부분의 ROS 2 패키지에서 필수로 넣는 태그
│   ├─ <buildtool_depend>…</buildtool_depend>: '빌드 시스템 지정(예: ament_cmake, ament_python)'  
│   ├─ <build_depend>…</build_depend> 또는 <depend>…</depend>: '빌드 시점에 헤더/라이브러리 등이 필요한 패키지'  
│   └─ <exec_depend>…</exec_depend> 또는 <depend>…</depend>: '런타임(노드 실행) 시 필요한 패키지'  
│
└─ 필요할 때만 작성하는 태그
    ├─ <build_export_depend>…</build_export_depend>: '이 패키지를 의존하는 다른 패키지가 빌드 시 필요할 때'  
    ├─ <test_depend>…</test_depend>: '유닛 테스트 및 정적 분석용 의존성'  
    ├─ <doc_depend>…</doc_depend>: '문서 생성 도구(rosdoc2 등) 의존성'  
    ├─ <url type="…">…</url>: '홈페이지·문서·소스 리포지터리 URL'  
    ├─ <author email="…">…</author>: '(ROS 1 호환) 저자 정보'  
    └─ <export>
        ├─ <build_type>…</build_type>: '빌드 백엔드 지정(ament_cmake, ament_python 등)'  
        └─ 기타 export 설정: 'pluginlib 플러그인 노출, launch API 등 추가 메타데이터'  
```
## `franka_bringup/package.xml`
전체 코드는 다음과 같습니다.
```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>franka_bringup</name>
  <version>1.0.0</version>
  <description>Package with launch files and run-time configurations for using Franka Robotics research robots with ros2_control</description>
  <maintainer email="support@franka.de">Franka Robotics GmbH</maintainer>
  <license>Apache 2.0</license>

  <buildtool_depend>ament_cmake</buildtool_depend>

  <exec_depend>franka_description</exec_depend>
  <exec_depend>franka_hardware</exec_depend>
  <exec_depend>franka_robot_state_broadcaster</exec_depend>
  <exec_depend>joint_state_publisher</exec_depend>
  <exec_depend>robot_state_publisher</exec_depend>
  <exec_depend>controller_manager</exec_depend>
  <exec_depend>joint_state_broadcaster</exec_depend>
  <exec_depend>rviz2</exec_depend>
  <exec_depend>xacro</exec_depend>

  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
```
- `<?xml version="1.0"?>` 과 `<?xml-model ...?>` 은 각각 xml 파일의 버전과 Schema 를 나타냅니다.
  - Schema 참조를 통해 IDE나 검증 도구가 태그 구조·속성·필수 요소 등을 자동 검사해 주어, 오타나 구조 오류를 미리 잡을 수 있도록 합니다.
- `format="3"` 는 ROS 2의 패키지 포맷 버전을 지정합니다.
  - format 1: ROS 1 호환
  - format 2,3,4: ROS 2 전용 (3이 가장 많이 쓰임)



```xml
  <name>franka_bringup</name>
  <version>1.0.0</version>
  <description>Package with launch files and run-time configurations for using Franka Robotics research robots with ros2_control</description>
  <maintainer email="support@franka.de">Franka Robotics GmbH</maintainer>
  <license>Apache 2.0</license>
```

태그 | 역할 | 왜 필요한가?
-- | -- | --
`<name>` | 패키지 식별자 (고유) | 빌드 시스템·런타임이 이 이름으로 패키지를 참조
`<version>` | 현재 버전 (semantic version 사용 권장) | 업데이트·의존성 충족 조건 등에 사용
`<description>` | 한 줄 요약 설명 | 패키지 역할을 빠르게 이해, GUI 툴에서 표시
`<maintainer>` | 유지보수자 이름·이메일 | 문제가 생겼을 때 연락할 책임자 정보
`<license>` | 사용 허가 라이선스 | 오픈소스 준수, 배포 시 법적 요구사항 충족




```xml
  <buildtool_depend>ament_cmake</buildtool_depend>

  <exec_depend>franka_description</exec_depend>
  ...
  <exec_depend>xacro</exec_depend>

  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>
```



```xml
  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```



## `franka_example_controllers/package.xml`
```cmake
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>franka_example_controllers</name>
  <version>1.0.0</version>
  <description>franka_example_controllers provides example code for controllingFranka Robotics research robots with ros2_control</description>
  <maintainer email="support@franka.de">Franka Robotics GmbH</maintainer>
  <license>Apache 2.0</license>

  <buildtool_depend>ament_cmake</buildtool_depend>

  <depend>controller_interface</depend>
  <depend>franka_msgs</depend>
  <depend>franka_semantic_components</depend>
  <depend>pinocchio</depend>
  <depend>pluginlib</depend>
  <depend>rclcpp</depend>
  <depend>rclcpp_lifecycle</depend>
  <depend>sensor_msgs</depend>
  <depend>std_srvs</depend>


  <test_depend>ament_cmake</test_depend>
  <test_depend>ament_cmake_clang_format</test_depend>
  <test_depend>ament_cmake_clang_tidy</test_depend>
  <test_depend>ament_cmake_copyright</test_depend>
  <test_depend>ament_cmake_cppcheck</test_depend>
  <test_depend>ament_cmake_flake8</test_depend>
  <test_depend>ament_cmake_gmock</test_depend>
  <test_depend>ament_cmake_lint_cmake</test_depend>
  <test_depend>ament_cmake_pep257</test_depend>
  <test_depend>ament_cmake_xmllint</test_depend>
  <test_depend>controller_manager</test_depend>
  <test_depend>hardware_interface_testing</test_depend>
  <test_depend>ros2_control_test_assets</test_depend>


  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```
# plugins.xml
## `franka_example_controllers/franka_example_controllers.xml`
```cmake
<library path="franka_example_controllers">
    <class name="franka_example_controllers/GravityCompensationExampleController"
           type="franka_example_controllers::GravityCompensationExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The gravity compensation controller only sends zero torques so that the robot does gravity compensation
        </description>
    </class>
    <class name="franka_example_controllers/JointImpedanceExampleController"
           type="franka_example_controllers::JointImpedanceExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The joint impedance example controller moves joint 4 and 5 in a very compliant periodic movement.
        </description>
    </class>
    <class name="franka_example_controllers/JointVelocityExampleController"
           type="franka_example_controllers::JointVelocityExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The joint velocity example controller moves joint 4 and 5 in a periodic movement.
        </description>
    </class>
    <class name="franka_example_controllers/JointPositionExampleController"
           type="franka_example_controllers::JointPositionExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The joint position example controller moves in a periodic movement.
        </description>
    </class>
    <class name="franka_example_controllers/CartesianVelocityExampleController"
           type="franka_example_controllers::CartesianVelocityExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The cartesian velocity example controller commands linear velocity with x and z components.
        </description>
    </class>
    <class name="franka_example_controllers/CartesianPoseExampleController"
           type="franka_example_controllers::CartesianPoseExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The cartesian pose example controller commands to translation on x and z components.
        </description>
    </class>
        <class name="franka_example_controllers/JointImpedanceWithIKExampleController"
           type="franka_example_controllers::JointImpedanceWithIKExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The joint impedance using inverse kinematics from moveit-OrocosKDL(LMA-ik) and commands torques based on joint impedance control law.
        </description>
    </class>
    <class name="franka_example_controllers/CartesianElbowExampleController"
           type="franka_example_controllers::CartesianElbowExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The cartesian pose example controller commands the elbow with the same initial pose configuration.
        </description>
    </class>
    <class name="franka_example_controllers/CartesianOrientationExampleController"
           type="franka_example_controllers::CartesianOrientationExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The cartesian orientation example controller commands to rotation around x axis.
        </description>
    </class>
    <class name="franka_example_controllers/ElbowExampleController"
           type="franka_example_controllers::ElbowExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The elbow example controller commands elbow position with zero cartesian velocity. Nullspace of the robot is actuated.
        </description>
    </class>
    <class name="franka_example_controllers/MoveToStartExampleController"
           type="franka_example_controllers::MoveToStartExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The move to start example controller moves the robot into default pose.
        </description>
    </class>
    <class name="franka_example_controllers/ModelExampleController"
           type="franka_example_controllers::ModelExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The franka model example controller evaluates and prints the dynamic model ofFranka Robotics Robots.
        </description>
    </class>
    <class name="franka_example_controllers/GripperExampleController"
           type="franka_example_controllers::GripperExampleController" base_class_type="controller_interface::ControllerInterface">
        <description>
            The Gripper example controller demonstrates the use of the Robot gripper.
        </description>
    </class>
</library>
```