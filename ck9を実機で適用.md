# 実機で動かす手順
以下のコマンドでrplidarとtf関係を構築したlaunchファイルを起動
```
roslaunch 2D_Navigation_Stack minimal.launch
```
そのあとnavigation stackを起動して2D Goalを指定すれば動く
```
roslaunch 2D_Navigation_Stack ck9_navigate.launch 
```
