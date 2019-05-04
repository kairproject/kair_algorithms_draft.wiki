# Setup
Open manipulator 작동 방법을 설명합니다.

## Hardware 연결 및 연결 체크
### Hardware 선 연결
- U2D2(붉은색)과 연결될 USB를 서버 컴퓨터에 연결한다.
- 보드(파란색)에 연결될 단자를 콘센트에 연결한다.
- 전원은 켜지 않는다.
- 아래 그림과 같이 연결한다.
![manipulator_connect](https://user-images.githubusercontent.com/17582508/57175431-07ae1400-6e87-11e9-9112-229f71723514.png)

### USB 연결 체크
- Mixcell을 켜서 현재 USB가 연결된 위치를 확인한다. 
    - Terminal에 `mixcell`
![mixcell](https://user-images.githubusercontent.com/17582508/57175450-43e17480-6e87-11e9-9b83-a896bf80e896.png)
- BAURATE=100000, MAX. ID=100으로 설정한다.
- 아래 그림에서 PORTS를 바꿔가면서 **SCAN** 버튼을 누른다.
![mixcell_setup](https://user-images.githubusercontent.com/17582508/57175878-f287b400-6e8b-11e9-9e7a-87e597540e4e.png)

    - 연결된 USB일 때, (아래 Error message는 무시해도 된다. (파란색 네모))
![mixcell_success](https://user-images.githubusercontent.com/17582508/57175453-46dc6500-6e87-11e9-9fec-fb9946647a97.png)

    - 연결된 USB가 아닐 때,
![mixcell_fail](https://user-images.githubusercontent.com/17582508/57175455-4a6fec00-6e87-11e9-8316-63b8b93cc062.png)

![image](https://user-images.githubusercontent.com/17582508/57175462-56f44480-6e87-11e9-857c-99b992c086df.png)

![image](https://user-images.githubusercontent.com/17582508/57175465-5c518f00-6e87-11e9-9503-ec81ba7e5b76.png)

![image](https://user-images.githubusercontent.com/17582508/57175467-64a9ca00-6e87-11e9-946e-6192f9da4d69.png)

![roscore](https://user-images.githubusercontent.com/17582508/57175620-31683a80-6e89-11e9-9c08-842d1aa919ab.gif)

![rosrun modud_kair_control pos_read_write py](https://user-images.githubusercontent.com/17582508/57175656-6f655e80-6e89-11e9-99fd-169d75e07847.gif)

![image](https://user-images.githubusercontent.com/17582508/57175470-6d020500-6e87-11e9-8937-af80d193adaa.png)

![image](https://user-images.githubusercontent.com/17582508/57175473-712e2280-6e87-11e9-9334-76b2325ed188.png)

![rosrun modud_kair_control open_manipulator_position_control py ](https://user-images.githubusercontent.com/17582508/57175728-fdd9e000-6e89-11e9-8175-df7da1684a21.gif)

![open_manipulator_goal_publisher](https://user-images.githubusercontent.com/17582508/57175732-10ecb000-6e8a-11e9-90ba-d9607fcc2fe7.gif)

![image](https://user-images.githubusercontent.com/17582508/57175478-7d19e480-6e87-11e9-9ba4-5d4b46bfc95b.png)

![manipulator_move](https://user-images.githubusercontent.com/17582508/57175740-2bbf2480-6e8a-11e9-8c86-4909003d2bcf.gif)


![image](https://user-images.githubusercontent.com/17582508/57175481-8dca5a80-6e87-11e9-9e81-cc93b0a6aab0.png)

![image](https://user-images.githubusercontent.com/17582508/57175482-91f67800-6e87-11e9-9606-c123e6f8b4ed.png)