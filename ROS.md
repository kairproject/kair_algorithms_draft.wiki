# ROS Installation 
## Ubuntu 16.04, ROS Kinetic
```
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
$ sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
$ sudo apt-get update
$ sudo apt-get install ros-kinetic-desktop-full
```

## rosdep 초기화
rosdep을 사용하면 컴파일하려는 소스에 대한 시스템 종속성을 쉽게 설치할 수 있습니다.
```
$ sudo rosdep init
$ rosdep update
```
## 환경 변수 설정
새 shell이 시작될 때마다 ROS 환경변수가 bash 세션에 자동으로 추가되도록 설정합니다.

bashrc 파일을 수정해줍니다.
```
$  gedit ~/.bashrc
```
bashrc 파일 맨 하단에
아래의 text를 모두 적습니다. 
```
alias eb='nano ~/.bashrc'
alias sb='source ~/.bashrc'
alias cw='cd ~/catkin_ws'
alias cs='cd ~/catkin_ws/src'
alias cm='cd ~/catkin_ws && catkin_make'

source /opt/ros/kinetic/setup.bash
source ~/catkin_ws/devel/setup.bash

export ROS_MASTER_URI=http://localhost:11311
export ROS_HOSTNAME=localthost
```
파일을 수정하고 저장한 후 마무리 해줍니다.
```
$  source ~/.bashrc
```
## 빌드 패키지에 대한 종속성 설치
ROS 명령어를 사용하는데 필요한 의존성 패키지 설치를 설치합니다.

설치하면 이후에 사용할 roscore, rospack, roscd 등의 명령어를 사용할 수 있습니다.
```
$  sudo apt install python-rosinstall python-rosinstall-generator python-wstool build-essential
```

## ROS 패키지를 찾거나 사용하는데 문제가 있을 때
ROS에서 사용되는 환경변수인 ROS_ROOT, ROS_PACAKGE_PATH 등이 제대로 설정되어 있는지 확인하는 명령어 입니다.
```
$  export | grep ROS
```

# Workspace 생성
## catkin_workspace 생성
```
$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/src
$ catkin_init_workspace

처음 작업공간을 만들었을 땐는 catkin_ws/src/ 폴더 안에 CMakeLists.txt 파일 하나가 존재합니다.

CMakeLists.txt 파일만 존재하지만 catkin_make 명령으로 이 작업공간을 "빌드"하는 것이 가능합니다.
cakin_make에 대한 추가 설명은 다음 링크를 참고해주세요.

$ cd ~/catkin_ws/
$ catkin_make
```

# ROS Package 생성/빌드
## ROS Package 구성
ROS workspace_folder 예시입니다
```
workspace_folder/        -- 작업공간
  src/                   -- 소스 폴더
    CMakeLists.txt       -- catkin이 제공하는 '최상위'의 CMake 파일,
    package_1/
      CMakeLists.txt     -- package_1에 대한 CMakeLists.txt 파일
      package.xml        -- package_1에 대한 매니패스트
    ...
    package_n/
      CMakeLists.txt     -- package_n에 대한 CMakeLists.txt 파일
      package.xml        -- package_n에 대한 매니패스트
```
std_msgs, roscpp, rospy에 대한 의존성을 가지는 ‘beginner_tutorials’ 패키지를 만들기 위해 catkin_creaet_pkg 스크립트를 사용합니다.

아래를 수행하면 package.xml과 CMakeLists.txt이 들어있는 beginner_tutorials 폴더가 만들어집니다.
```
 $ cd ~/catkin_ws/src
 $ catkin_create_pkg kair_algorithms std_msgs rospy roscpp
 # catkin_create_pkg <package_name> [depend1] [depend2] [depend3]
```
## catkin_make
```
 $ cd ~/catkin_ws
 $ catkin_make
```
rospack 명령어를 사용하여 의존성을 가지는 패키지들을 확인할 수 있습니다.

beginner_tutorials > rospy > roscpp
```
 $ rospack depends1 kair_algorithms
 $ roscd kair_algorithms
 $ cat package.xml
```

# ROS 노드 이해하기
ROS graph의 개념을 소개하고 roscore, rosnode, rosrun 을 다루고 있습니다.
```
그래프 컨셉 소개
- Nodes
- Messages
- Topics
- Master
- rosout
- roscore
```
rospack 명령어를 사용하여 의존성을 가지는 패키지들을 확인할 수 있다.

beginner_tutorials > rospy > roscpp
```
 $ roscore
```
rosnode list 명령어는 실행중인 노드를 보여줍니다.
```
 $ rosnode list
 
   /rosout
```
패키지 안의 노드를 직접 실행할 수 있게 해줍니다. (package path를 몰라도 됩니다.)
```
 $ rosrun turtlesim turtlesim_node
 
 # rosrun [package_name] [node_name]
```
```
 $ rosnode list
 
   / rosout
   / tutlesim
   
 $ rosnode ping my_turtle
```