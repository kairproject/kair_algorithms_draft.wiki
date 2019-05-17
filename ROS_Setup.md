# ROS 설치 
## 1. Docker 이용하여 ROS 및 프로젝트 환경 사용
ROS 설치를 위해서는 다음 Dockerfile을 참고해주시기 바랍니다.<br>
[Dockerfile for kairproject using ROS](https://github.com/kairproject/kair_algorithms_draft/blob/master/Dockerfile)

## 2. Local에 ROS 설치와 프로젝트를 위한 환경 설정
Dockerfile을 참고하여 local에서 ROS를 설치하여 환경을 설정하여 사용하시기 바랍니다. <br>
Dockerfile의 명령줄 앞에 `sudo` 명령어를 사용하여 설치합니다.


# ROS Workspace
## 1. initial workspace
### catkin workspace
```
$ cd ~/catkin_ws/src
```
처음 작업공간을 만들었을 땐는 catkin_ws/src/ 폴더 안에 CMakeLists.txt 파일 하나가 존재합니다.<br>
위의 설치 및 환경설정을 따라오셨으면 catkin_ws/src/ 안에 이미 폴더들이 있을 것 입니다.
### ROS 파일 빌드
catkin_make 명령으로 이 작업공간을 "빌드"하는 것이 가능합니다.
```
$ cd ~/catkin_ws/
$ catkin_make  
```

<img src="https://user-images.githubusercontent.com/37301677/57565714-911c9380-73fd-11e9-8e68-91d872bffbd1.png" width="200" height="180"/>  
<img src="https://user-images.githubusercontent.com/37301677/57565715-92e65700-73fd-11e9-96a8-b6766ad4674c.png" width="400" height="180"/>  

## 2. ROS Package 생성/빌드
### ROS Package 구성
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
<img src="https://user-images.githubusercontent.com/37301677/57565714-911c9380-73fd-11e9-8e68-91d872bffbd1.png" width="200" height="180"/>  
<img src="https://user-images.githubusercontent.com/37301677/57565715-92e65700-73fd-11e9-96a8-b6766ad4674c.png" width="400" height="180"/>  


예시)
std_msgs, roscpp, rospy에 대한 의존성을 가지는 ‘beginner_tutorials’ 패키지를 만들기 위해 catkin_creaet_pkg 스크립트를 사용합니다.<br>
아래를 수행하면 package.xml과 CMakeLists.txt이 들어있는 beginner_tutorials 폴더가 만들어집니다.
```
 $ cd ~/catkin_ws/src
 $ catkin_create_pkg beginner_tutorials std_msgs rospy roscpp
 # catkin_create_pkg <package_name> [depend1] [depend2] [depend3]
```
