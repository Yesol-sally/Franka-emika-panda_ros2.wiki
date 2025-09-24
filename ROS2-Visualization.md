# MoveIt2
이 문서는 공식 사이트의 내용을 기반으로 합니다.

https://moveit.picknik.ai/main/index.html

# rosbag
[[rosbag/Commandline - ROS Wiki](https://wiki.ros.org/rosbag/Commandline)](https://wiki.ros.org/rosbag/Commandline)

[[rosbag 사용하기 : 토픽 녹화 및 재생 | winterblooom (EunGi Han)](https://winterbloooom.github.io/robotics/ros/2022/05/22/rosbag.html)](https://winterbloooom.github.io/robotics/ros/2022/05/22/rosbag.html)

### 직접 rosbag record 하기

```
$ rosbag record -a // 모든 토픽 저장하기

$ rosbag record <토픽 이름1> <토픽 이름2> , ... //특정 토픽만 저장하기

$ rosbag record -O <bag 파일이름> <저장경로> // 원하는 bag파일 이름과 저장경로 지정
```

```
$ rosbag info <rosbag_name.bag>  // 저장된 bag파일의 정보 출력

$ rosbag play <bag 파일이름1> <bag 파일이름2> ... // bag파일 재생

	$ rostopic echo <토픽 이름> 를 사용하여 위 재생 결과 확인가능

$ rosbag play -l <bag 파일이름> // bag 파일 무한 재생
// 또는 $ rosbag play -loop <bag 파일이름>

rosbag play <bag 파일이름> --topics <토픽이름1> <토픽이름2> ... // 특정 토픽만 재생
```

### launch file에서 rosbag record 하기

```
<node pkg="rosbag" type="play" name="rosbag_play" required="true" args="$(find my_pkg)/rosbag/my_bag_record.bag -l --topics /imu/mag /scan /ublox_gps/fix"/>
```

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

### bagfile csv 파일로 변환

1. 오픈소스

[**[rosbag_to_csv](https://github.com/AtsushiSakai/rosbag_to_csv)**](https://github.com/AtsushiSakai/rosbag_to_csv)

1. 코드

```
## 한 개의 토픽만 저장
$ rostopic echo -b [bag 파일 이름] -p [토픽 이름] > [csv파일 이름]

## 여러 개의 토픽을 저장(각기 다른 파일)
$ rostopic echo -b [bag 파일 이름] -p [토픽 이름] > [csv파일 이름] && rostopic echo -b [bag 파일 이름] -p [토픽 이름] > [csv파일 이름] ...

(예) rostopic echo -b my_bag_record -p /imu/mag > mag_data.csv
```


# rqt


# Rviz


# Gazebo

#