실행에 앞서, 기존의 코드를 활용하되 변경해야 할 부분을 정리해보자
1. cpp, hpp
2. Cmake, xml
3. launch file (Gazebo)


```cpp
  if (initialization_flag_) {
    for (int i = 0; i < num_joints; ++i) {
      initial_q_.at(i) = state_interfaces_[i].get_value();
    }
    initialization_flag_ = false;
    if (!is_gazebo_) {
      initial_robot_time_ = state_interfaces_.back().get_value();
    }
    elapsed_time_ = 0.0;
  }
```
> 1. 위 코드는 맨 처음 한번만 실행됩니다. if(initialization_flag_)`로 첫 호출(또는 재활성화)여부를 판단합니다.
>
>   - if문 실행 시 joint 수 만큼 `initial_q_.at(i)`에 state 값이 저장됩니다.
>
>   - `initialization_flag_ = false;` 로 이후에는 실행되지 않도록 합니다.
>  
>   2. `if (!is_gazebo_)` 는 실제 물리 로봇 실행인지, 시뮬레이터(가제보) 실행인지 판별합니다. 즉, 가제보 동작중이 아니라면 실행됩니다.
>
>   - `!is_gazebo_ 는 on_configure()` 단계에서 ROS 파라미터 "gazebo" 값을 읽어와서 세팅됩니다:
>
>   - `state_interfaces_.back().get_value()` : state_inferface에서 `.back()`으로 마지막 값(/robot_time)을 지목하고 `.get_value()` 로 읽어옵니다. 이것을initial_robot_time_ 에 저장 → 시간 기준점 설정
>
>   3.  `elapsed_time_ = 0.0;` : 경과시간을 초기화 합니다.


```cpp
 else {
    if (!is_gazebo_) {
      robot_time_ = state_interfaces_.back().get_value();
      elapsed_time_ = robot_time_ - initial_robot_time_;
    } else {
      elapsed_time_ += trajectory_period_;
    }
  }
```
맨 처음 또는 재활성화 된것이 아니라면 위 코드가 실행됩니다.

가제보 시뮬레이터에서의 실행이 아니라면 로봇의 현재시간과 경과시간(elapsed time)을 구합니다.

시뮬레이터에서의 실행이라면 고정된 trajectory_period_ (주기) 만큼 더해 줍니다.