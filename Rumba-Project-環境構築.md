# VMwareにROSの環境を構築

以下のURLを参考に導入を行う  
https://github.com/MMM-lab/TUKUBA_2021/wiki/VMware%E4%B8%8A%E3%81%ABubuntu%E3%81%A8ROS%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89 

たまに以下のようなエラーが出るがコマンドで対処できる  
E: ロック /var/lib/dpkg/lock-frontend が取得できませんでした - open (11: リソースが一時的に利用できません)  
https://marginalia.hatenablog.com/entry/2019/07/03/133854

# Navigation_Stackに必要なパッケージのインストール
以下のURLのコマンドを順に打つ  
https://github.com/MMM-lab/TUKUBA_2021/wiki/ROS%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89

# catkin_wsの作成
```
mkdir -p ~/catkin_ws/src
```
```
cd ~/catkin_ws/src
```
```
catkin_init_workspace
```
```
cd ~/catkin_ws/
```
```
catkin_make
```
```
source devel/setup.bash
```
# VMware上でのgazebo環境
.bashrcに以下を書き込む  
```
export SVGA_VGPU10=0
```

[Err] [REST.cc:205] Error in REST request during startup gazebo  
https://qiita.com/k-koh/items/d99ab9b0964c7f994cf1

# Arduino IDEのインストール
以下2つのURLを参考にインストールを行う  
https://symfoware.blog.fc2.com/blog-entry-2230.html  
https://www.henjins-toolbox.tech/entry/install-ArduinoIDE1.8.9

# Arduino IDEにrosserialインストール
```
sudo apt-get install ros-melodic-rosserial-arduino
```
```
sudo apt-get install ros-melodic-rosserial
```
```
cd arduino-1.8.13/libraries/
```
```
rosrun rosserial_arduino make_libraries.py .
```

# Arduino rosserial テスト
```
sudo chmod a+rw /dev/ttyACM0
```
```
rosrun rosserial_python serial_node.py /dev/ttyACM0 _baud:=115200
```