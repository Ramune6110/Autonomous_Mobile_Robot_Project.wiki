# ck9_gazebo
以下のコマンドでrvizとgazebo上にロボットを起動する
```
roslaunch ck9_gazebo ck9_gazebo.launch
```
起動したロボットを様々な方向に移動するには以下のコマンドでcmd_velを送る
```
rosrun 2D_Navigation_Stack key_teleop.py
```
navigation-stackは以下のコマンドで起動
```
roslaunch ck9_navigation ck9_navigation.launch
```