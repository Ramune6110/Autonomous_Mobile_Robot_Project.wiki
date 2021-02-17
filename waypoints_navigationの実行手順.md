# STEP1
waypoints_navigation内のyamlディレクトリで以下のコマンドを実行
```
rosrun waypoints_navigation save_odometry
```
上記実行後, ロボットをランダムに移動して0.5m刻みでodomを保存する

# STEP2
waypoints_navigationの実行
```
roslaunch 2D_Navigation_Stack ck9_gazebo.launch
```
```
roslaunch 2D_Navigation_Stack ck9_navigate.launch
```
```
roslaunch waypoints_navigation waypoints_publish.launch 
```
これで順準にwaypointを目指して動く