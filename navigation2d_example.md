# 実行手順

```
$ sudo chmod 666 /dev/ttyACM0
```
```
$ roslaunch navigation2d_example move_base.launch
```
```
$ roslaunch rplidar_ros rplidar.launch
```
```
$ rosrun rosserial_python serial_node.py /dev/ttyACM0
```