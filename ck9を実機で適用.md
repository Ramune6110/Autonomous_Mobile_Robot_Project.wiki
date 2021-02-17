# 実機で動かす手順
以下のコマンドでrplidarとtf関係を構築したlaunchファイルを起動
```
sudo chmod 666 /dev/ttyUSB0
```
```
roslaunch 2D_Navigation_Stack minimal.launch
```
ArduinoとROSを接続する
```
sudo chmod 666 /dev/ttyACM0
```
```
rosrun rosserial_python serial_node.py /dev/ttyACM0
```
そのあとnavigation stackを起動して2D Goalを指定すれば動く
```
roslaunch 2D_Navigation_Stack ck9_navigate.launch 
```
