* 설치과정 참고 사이트
  * https://puzzling-cashew-c4c.notion.site/ROS-2-for-G-Camp-6f86b29e997e445badb69cc0af825a71
* workspace, package 생성
  * https://github.com/CDSL-UoS/Study_ROS2_2024-1/blob/main/add01-How-to-make-ROS2-Workspace.md
## [ROS2 기본구조]
### workspace 기본구조
```
my_workspace/
├── src/
├── build/
├── install/
└── log/
```
이때, `build`, `install`, `log` 파일의 경우 `colcon build`에 의해 자동으로 생성되는 파일이다.

**1. src(source)**
* 패키지의 소스코드, message/service 등의 정의, 실행파일 포함
* src 안의 패키지들은 각각의 디렉토리를 가지며, 디렉토리 안에는 소스파일, Cmakelists.txt, package.xml 등이 있다.

**2. build**
* 중간 빌드파일 저장
* CMake 와 colcon이 생성한 빌드파일 포함, 빌드과정에서 생성된 오브젝트 파일(.o), 빌드 시 발생한 중간파일 등이 저장된다.

**3. install**
* 빌드가 완료된 후 설치된 패키지들이 위치하는 디렉토리
* 패키지의 실행파일, 라이브러리, 설정파일 등
* 각 패키지 별로 lib, share, include 등 설치된 파일들의 목적지 디렉토리가 포함된다. 
* 실행환경에서는 이 경로를 통해 빌드된 패키지를 실행한다.

**4. log**
* 빌드 또는 실행과정에서 발생한 로그파일들이 저장된다. 빌드오류/경고/실행 중 발생한 문제등을 추적하는데 유용하다.
* 각 빌드 및 실행 박업의 로그파일들이 날짜 및 시간별로 저장된다.

### package 기본구조
```
my_package/
├── CMakeLists.txt
├── package.xml
├── src/
├── include/
└── launch/
```

**1. CmakeLists.txt**
* Cmake 빌드시스템을 위한 설정파일 : 패키지의 빌드방법, 의존성, 컴파일 옵션 등을 정의
* Cmake 명령어들이 포함되며, `add_executable`, `find_package`, `target_link_libraries` 등을 사용하여 패키지 빌드과정 정의
    
**2. package.xml**
* ROS2 패키지 metadata 파일 : 패키지 이름, 버전, 의존성, 라이선스 정보 등을 정의
* xml 형식으로 작성되며, 패키지가 필요로 하는 패키지나 시스템 의존성 명시

**3. src(source)**
* 패키지의 소스코드 포함

**4. include**
* 패키지의 헤더파일 포함(주로 c++ 해더파일 포함, IDL 파일이나 템플릿 라이브러리, .hpp 파일, #define을 포함하고 있는 해더파일 등이 포함될 수 있다.)

**5. launch**
* 파이썬 기반의 launch 파일 (xml, yaml, python기반의 launch file이 지원된다.)

**6. 기타**
* 기본 구조외에도, `config`폴더 안의 yaml`파일, `rviz`폴더의 `rviz`파일, `urdf, xacro`파일이 있다.

## [ROS2 build 과정]
**요약**
```
* package.xml = “이 패키지는 어떤 빌드시스템과 어떤 다른 패키지에 의존하는가”를 colcon/ament 에게 알려준다.

* CMakeLists.txt = “colcon이 설정해 준 환경에서 이 패키지를 어떻게 컴파일·링크할 것인가”를 CMake 에게 알려준다

* 헤더(.hpp)와 소스(.cpp) =  CMake 설정(인클루드 경로, 컴파일 플래그 등)에 따라 컴파일러가 처리하도록 한다.
```

**1. 의존성 해석 단계 (colcon/ament) – package.xml**

- colcon build 를 실행하면 먼저 각 패키지의 package.xml 을 읽어서 어떤 빌드 도구(buildtool_depend)를 쓸지 (예: ament_cmake)
어떤 패키지들을 빌드·런타임 의존으로 설치·로딩해야 할지 결정합니다.

- 이 정보에 따라 내부적으로 AMENT_PREFIX_PATH 나 CMAKE_PREFIX_PATH 같은 환경 변수를 설정해 주고,
이후 CMake 단계에 넘겨줄 인수(의존 패키지 경로 등)를 준비합니다.



**2. 빌드 설정 단계 (CMake) – CMakeLists.txt**

- colcon/ament이 설정해 준 환경 하에서 cmake 명령이 CMakeLists.txt를 읽고 빌드할 타겟(라이브러리, 실행 파일),추가(include)할 디렉토리,
링크할 의존 라이브러리(rclcpp, std_msgs 등)등을 구성한 뒤,Makefile(또는 Ninja 빌드 파일)을 생성합니다.


**3. 컴파일 단계 – 소스(.cpp/.hpp)**

- 생성된 Makefile을 통해 실제 g++(또는 clang++)가 호출되어 .cpp 파일을 파싱 #include "my_node.hpp" 등으로 헤더(.hpp)를 가져와서
오브젝트(.o) 파일을 만듭니다. 이후 오브젝트들을 링크하여 실행 파일이나 라이브러리를 완성합니다.
- hpp에는 Interface(선언부)가 포함되며, cpp에는 실제 함수와 로직이 포함된다.

**4. Link 단계**
- 여러 개의 목적 파일(`.o`)과 필요 라이브러리(`.a`/`.so`)를 하나의 실행 파일(또는 라이브러리)로 결합
- **심볼 해석**(함수·변수 이름 매칭) 및 **라이브러리 종속성** 연결
- 이때, CmakeLists, 환경변수, Cmake변수, xml 파일에 의해서 Link 정보가 온다.


비유를 들자면, **xml은 재료, CmakeList는 조리법**

### ROS 2에서의 **Build** vs **Compile** 차이


| 구분        | Compile (컴파일)                                    | Build (빌드)                                                |
|------------|-----------------------------------------------------|-------------------------------------------------------------|
| **정의**     | 소스 코드(.cpp/.c 등)를 목적 파일(.o/.obj)로 변환             | 전체 패키지를 빌드 시스템으로 처리해 실행 가능한 바이너리까지 완성 |
| **실행 명령** | 직접 `g++ -c foo.cpp -o foo.o` 등으로 호출               | `colcon build` (또는 `ament build`)                          |
| **단계**     | 1. 전처리(`-I`로 include)                             | 1. **의존성 해석** (`package.xml` → colcon/ament)            |
|            | 2. 컴파일러 호출 (`-std=c++17`, `-O2` 등 플래그 포함)      | 2. **CMake 설정** (`CMakeLists.txt` 읽고 Makefile/Ninja 생성) |
|            |                                                     | 3. **Compile** (`.cpp` → `.o`)                               |
|            |                                                     | 4. **Link** (`.o` → 실행 파일(.so/.a/.exe) 생성)            |
|            |                                                     | 5. **Install & Test** (`install/` 배치, `colcon test` 등)      |
| **책임 범위** | *소스 → 오브젝트*                                   | *의존성 관리 → 최종 실행 파일/라이브러리/설치까지*           |
| **결과물**   | `.o`, `.obj`                                        | `install/` 폴더의 바이너리, 라이브러리, 런치 파일 등          |

---
**요약**

- **Compile**  
  - C++ 컴파일러(`g++`, `clang++`)가 **개별 소스 파일**을 목적 파일로 변환  
  - 헤더 포함, 문법 체크, 최적화 옵션 적용

- **Build**  
  - `colcon build`(또는 `ament build`) 명령이  
    1. `package.xml`로 의존성을 해석하고  
    2. `CMakeLists.txt`로 빌드 설정을 구성(CMake → Makefile/Ninja)  
    3. 실제 **Compile** 단계 수행  
    4. 링킹, 설치, 테스트까지 모두 수행  

따라서 **Compile은 빌드(Build)의 일부 단계**이고, **Build는 Compile을 포함한 “프로젝트 전체 처리 과정”**