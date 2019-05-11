# Setup
기본적인 OpenManipulator 작동 방법을 설명합니다.

## Hardware 연결 및 연결 체크
### Hardware 각 부위 사진
|<img src="https://user-images.githubusercontent.com/17582508/57175431-07ae1400-6e87-11e9-9112-229f71723514.png" width="260" height="180"/>|<img src="https://user-images.githubusercontent.com/17582508/57176335-e0a90f80-6e91-11e9-90c8-4c9f57cb24a5.png" width="260" height="180"/>|<img src="https://user-images.githubusercontent.com/17582508/57176337-e30b6980-6e91-11e9-8aa5-64929336d74d.png" width="260" height="180"/>|
|:--:|:--:|:--:|
|Manipulator|U2D2|Board|

### Hardware 선 연결
- U2D2(빨간색 네모)과 연결될 USB를 서버 컴퓨터에 연결한다.(연결되면 분홍색 불이 들어온다.)
- 보드(파란색 네모)에 연결될 단자를 콘센트에 연결한다.
- 전원은 켜지 않는다.
- 아래 그림과 같이 연결한다.  
![manipulator_setting](https://user-images.githubusercontent.com/17582508/57176419-c02d8500-6e92-11e9-9edf-013045015bd9.png)

### USB 연결 체크
> _[동현님 Mixcell 연결체크 하는 이유 적어주세요.]_

- Mixcell을 켜서 현재 USB가 연결된 위치를 확인한다. 
    - Terminal에 `mixcell` 명령 실행 (아래 그림과 같이 실행됩니다.)
![mixcell](https://user-images.githubusercontent.com/17582508/57175450-43e17480-6e87-11e9-9b83-a896bf80e896.png)
- BAURATE=1000000, MAX. ID=100으로 설정한다.

- 아래 그림에서 PORTS를 바꿔가면서 **SCAN** 버튼을 누른다.
![mixcell_setup](https://user-images.githubusercontent.com/17582508/57175878-f287b400-6e8b-11e9-9e7a-87e597540e4e.png)

|<img src="https://user-images.githubusercontent.com/17582508/57175453-46dc6500-6e87-11e9-9fec-fb9946647a97.png" width="260" height="180"/>|<img src="https://user-images.githubusercontent.com/17582508/57175455-4a6fec00-6e87-11e9-8316-63b8b93cc062.png" width="260" height="180"/>|
|:--:|:--:|
|연결된 USB일 때| 연결된 USB가 아닐 때|

    - 연결된 USB일 때, (아래 Error message는 무시해도 된다. (파란색 네모))
![mixcell_success](https://user-images.githubusercontent.com/17582508/57175453-46dc6500-6e87-11e9-9fec-fb9946647a97.png)

    - 연결된 USB가 아닐 때,
![mixcell_fail](https://user-images.githubusercontent.com/17582508/57175455-4a6fec00-6e87-11e9-8316-63b8b93cc062.png)

> _[동현님 아래 작업 체크 하는 이유 적어주세요.]_
- `~/catkin_ws/src/modud_kair_control/scripts` path의 파일들 중 `pos_read_write.py`를 실행시켜 `DEVICENAME='dev/ttyUSB0'`와 같이 SCAN이 되는 PORT를 입력한다.
![pos_read_write_test](https://user-images.githubusercontent.com/17582508/57175462-56f44480-6e87-11e9-857c-99b992c086df.png)
    - 성공 시
![pos_read_write_test_success](https://user-images.githubusercontent.com/17582508/57175465-5c518f00-6e87-11e9-9503-ec81ba7e5b76.png)

## 실행
- 보드 전원을 켠다.
![board_power_on](https://user-images.githubusercontent.com/17582508/57176444-26b2a300-6e93-11e9-89f4-969d22fb9a14.png)

- terminal을 실행한다. (각 명령마다 개별적인 terminal에 실행한다.)
    - `roscore` 실행.
![roscore](https://user-images.githubusercontent.com/17582508/57175620-31683a80-6e89-11e9-9c08-842d1aa919ab.gif)
    - `rosrun modud_kair_control pos_read_write.py` 실행.(이 때, 주의할 점은 켰을 때의 위치로 manipulator가 고정되기 때문에 아래 그림과 같이 손으로 받쳐준다.)
![manipulator_setting](https://user-images.githubusercontent.com/17582508/57175470-6d020500-6e87-11e9-8937-af80d193adaa.png)
![rosrun modud_kair_control pos_read_write py](https://user-images.githubusercontent.com/17582508/57175656-6f655e80-6e89-11e9-99fd-169d75e07847.gif)
        - 시작 상태 그림.
![manipulator_setting_image](https://user-images.githubusercontent.com/17582508/57175473-712e2280-6e87-11e9-9334-76b2325ed188.png)
    - `rosrun modud_kair_control open_manipulator_position_control.py` 실행.
![rosrun modud_kair_control open_manipulator_position_control py ](https://user-images.githubusercontent.com/17582508/57175728-fdd9e000-6e89-11e9-8175-df7da1684a21.gif)
    - `rosrun modud_kair_control open_manipulator_goal_publisher.py` 실행. 아래 그림과 같이 0, 1, 2, 3을 고를 수 있다.
![open_manipulator_goal_publisher](https://user-images.githubusercontent.com/17582508/57175732-10ecb000-6e8a-11e9-90ba-d9607fcc2fe7.gif)
        - 0 을 입력하면 아래와 같이 초기 상태로 변경되는 것을 확인 할 수 있다. (3, 4는 입력하지 말자. 현재 step input으로 구현되어 있어서 빠르게 움직인다.)  
![image](https://user-images.githubusercontent.com/17582508/57175478-7d19e480-6e87-11e9-9ba4-5d4b46bfc95b.png)
        - 실행 모습  
![manipulator_move](https://user-images.githubusercontent.com/17582508/57175740-2bbf2480-6e8a-11e9-8c86-4909003d2bcf.gif)

## 종료
- Terminal 종료 순서
    1. `open_manipulator_goal_publisher.py`
    2. `open_manipulator_position_control.py`
    3. `pos_read_write.py`
- 보드의 전원 OFF시 로봇이 바닥에 떨어져 충격을 받는 것을 방지하기 위해 아래와 같이 로봇을 손으로 잡은 채로 꺼준다.  
![robot_catch_off](https://user-images.githubusercontent.com/17582508/57175481-8dca5a80-6e87-11e9-9e81-cc93b0a6aab0.png)