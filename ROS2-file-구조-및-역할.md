이 문서는 아래의 코드를 기반으로 ROS2 파일의 역할/구조를 설명합니다.
https://github.com/frankaemika/franka_ros2

<img src="https://github.com/user-attachments/assets/c4a9ae91-7fe5-4618-835f-b22291bad876" width = "200" height = "500">
<img src = "https://github.com/user-attachments/assets/b4764d77-73f9-47cd-97ac-bd5974e938d1" width = "200" height = "500">

## franka_example_controllers
```
franka_example_controllers/
├── .vscode/
├── include/
├── src/
├── CMakeLists.txt
├── franka_example_controllers.xml
└── package.xml
```

### vscode.
이 폴더는 **VS Code를 편리하게 쓰기 위한 IDE(Visual Studio Code) 설정**으로, 워크스페이스를 열면,  VS Code Python/C++ 확장, CMake Tools 확장, Dev Container 확장 등에 의해서 자동으로 생성된다.

위 폴더에는 c_cpp_properties.json 및 setting.json이 존재한다.
- JSON 파일이란 : 시스템 간의 데이터 전송 시 정해진 규칙 또는 포맷이 정의된 파일 형식중 하나이다.(xml, yaml도 있음)
  - YAML 모델이 JSON 보다 좀 더 복잡하기 때문에 파싱하고 생성하는데 YAML이 더 느리다.
    - 출처: [https://inpa.tistory.com/entry/YAML-📚-yaml-개념-문법-이해하기-💯-총정리](https://inpa.tistory.com/entry/YAML-%F0%9F%93%9A-yaml-%EA%B0%9C%EB%85%90-%EB%AC%B8%EB%B2%95-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0-%F0%9F%92%AF-%EC%B4%9D%EC%A0%95%EB%A6%AC) [Inpa Dev 👨‍💻:티스토리]

**c_cpp_properties.json**

VS Code가 어떤 경로에서 헤더를 찾고 어떤 언어 표준으로 코드를 분석할지 알려주는 역할을 한다.
```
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
```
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


### /include(.hpp), /src(.cpp)
**cartesian_orientation_example_controller.hpp**

<img src = "https://github.com/user-attachments/assets/f8af1742-ad6e-46aa-bd76-f10611ad5270" width = "600" height = "600">




**cartesian_orientation_example_controller.cpp**




### CMakeLists.txt

### franka_example_controllers.xml

### package.xml