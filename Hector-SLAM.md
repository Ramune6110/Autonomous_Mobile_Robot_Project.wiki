# 実行手順

```
$ roscore
```
```
$ sudo chmod 666 /dev/ttyUSB0
```
```
$ roslaunch rplidar_ros rplidar.launch
```
```
$ roslaunch hector_slam_launch tutorial.launch
```

ロボットを手で持って動かすと実際に動いている様子が分かる。Hector SLAMはodometryの情報なしでSLAMを行えるので、非常に便利。