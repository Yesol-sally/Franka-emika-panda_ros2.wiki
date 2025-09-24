# rosbag

rosbag은 퍼블리시 한 topic 값을 record 해주는 기능이라고 보면 된다.

그리고 record 한 값을 다시 play (재생)할 수도 있다.

[rosbag - ROS Wiki](https://wiki.ros.org/rosbag/Commandline)

[rosbag 참고 블로그](https://winterbloooom.github.io/robotics/ros/2022/05/22/rosbag.html)


## 직접 rosbag record 하기

```
$ rosbag record -a // 모든 토픽 저장하기

$ rosbag record <토픽 이름1> <토픽 이름2> , ... //특정 토픽만 저장하기

$ rosbag record -O <bag 파일이름> <저장경로> // 원하는 bag파일 이름과 저장경로 지정
```

## rosbag 출력하기
```
$ rosbag info <rosbag_name.bag>  // 저장된 bag파일의 정보 출력

$ rosbag play <bag 파일이름1> <bag 파일이름2> ... // bag파일 재생

	$ rostopic echo <토픽 이름> 를 사용하여 위 재생 결과 확인가능

$ rosbag play -l <bag 파일이름> // bag 파일 무한 재생
// 또는 $ rosbag play -loop <bag 파일이름>

rosbag play <bag 파일이름> --topics <토픽이름1> <토픽이름2> ... // 특정 토픽만 재생
```

## launch file에서 rosbag record 하기

```
    # rosbag record 명령어 추가
    record = ExecuteProcess(
        cmd=[     
        'ros2', 'bag', 'record','-d', '20', '-a', '-o', '/home/airplon/cdc_final/src/bag_0831/qpcv1_3',],      
        output='screen'
    )

    return LaunchDescription([
        qpcv_node,
        system_node,
        record,
        TimerAction(
            period=20.0,  # 30초 후에 종료
            actions=[Shutdown()]
        )
    ])
```

## bagfile csv 파일로 변환

- 오픈소스 활용 : [**[rosbag_to_csv](https://github.com/AtsushiSakai/rosbag_to_csv)**](https://github.com/AtsushiSakai/rosbag_to_csv)

- 코드 활용

```
## 한 개의 토픽만 저장
$ rostopic echo -b [bag 파일 이름] -p [토픽 이름] > [csv파일 이름]

## 여러 개의 토픽을 저장(각기 다른 파일)
$ rostopic echo -b [bag 파일 이름] -p [토픽 이름] > [csv파일 이름] && rostopic echo -b [bag 파일 이름] -p [토픽 이름] > [csv파일 이름] ...

(예) rostopic echo -b my_bag_record -p /imu/mag > mag_data.csv
```

## (python)bagfile plot 예시

- 파일 이름: `mybag_file.bag`, `mybag_file.csv`
- 토픽 이름: `/position`, `/time`

### .bag
```python
import rosbag
import matplotlib.pyplot as plt

bagfile = "mybag_file.bag"

time_data = []
pos_data = []

with rosbag.Bag(bagfile) as bag:
    for topic, msg, t in bag.read_messages(topics=["/time", "/position"]):
        if topic == "/time":
            time_data.append(msg.data)          # std_msgs/Float64 타입 가정
        elif topic == "/position":
            pos_data.append(msg.data)           # std_msgs/Float64 타입 가정

plt.figure()
plt.plot(time_data, pos_data, label="position")
plt.xlabel("time [s]")
plt.ylabel("position")
plt.legend()
plt.title("Plot from rosbag")
plt.show()
```


### .csv
```python
import pandas as pd
import matplotlib.pyplot as plt

csvfile = "mybag_file.csv"

df = pd.read_csv(csvfile)

plt.figure()
plt.plot(df["/time"], df["/position"], label="position")
plt.xlabel("time [s]")
plt.ylabel("position")
plt.legend()
plt.title("Plot from CSV")
plt.show()
```

# RQt
rqt는 플러그인 형태로 인터페이스를 구현가능한 GUI 프레임워크로, 종합 GUI 툴박스이다.

대표적으로 rqt_graph,  Topic Monitor 를 많이 사용하고 기능은 매우 다양하다.

[RQt 참고자료 - 오로카 카페](https://cafe.naver.com/openrt/24231)

### 설치 방법
```
sudo apt update
sudo apt install ros-{DISTRO}-rqt*
```

### 실행방법

- **RQt 를 실행 후 GUI 툴에서 실행**

```
rqt
```

`plugins > Topics > Topic Monitor` 경로로 들어가서 Topic 통신이 어떻게 되고 있는지 확인해보자.

- **ros2 run 명령어 사용**

```
ros2 run rqt_msg rqt_msg
```

- **단축 명령어 사용**

```
rqt_graph
rqt_topic
```

또는 직접 alias를 지정해서 단축 명령어를 사용할수도 있다.

# MoveIt2
이 문서는 공식 사이트의 내용을 기반으로 합니다.

https://moveit.picknik.ai/main/index.html