# Gazebo用Raspberry Pi Mouseのセットアップ

GazeboでRaspberry Pi Mouseをシミュレーションするためのセットアップ方法

## 動作確認済み環境

* Ubuntu Desktop 14.04 LTS 64bit
* ROS Indigo
* Gazebo 2

ROSのインストールについては[ROS Wiki](http://wiki.ros.org/indigo/Installation/Ubuntu)や[弊社ブログ](http://products.rt-net.jp/micromouse/archives/2985)をご覧ください。

apt-getでインストールできる必要なパッケージは以下の通りです。

* ros-indigo-desktop-full
* ros-indigo-gazebo-ros-control
* ros-indigo-ros-controllers

以下のコマンドでインストールすることができます。
```
sudo apt-get install ros-indigo-desktop-full ros-indigo-gazebo-ros-control ros-indigo-ros-controllers
```

apt-getコマンドは以下のコマンドでパッケージリストを最新版にした状態で実行してください。
```
sudo apt-get update
```

raspimouse_simの実行にはraspimouse_rosのファイルが必要になります。

[GitHub](https://github.com/ryuichiueda/raspimouse_ros)で公開されていますので、ダウンロードし、パッケージをビルドしておきます。

Gitが使える環境であれば以下のコマンドでダウンロードすることが可能です。

```
git clone https://github.com/ryuichiueda/raspimouse_ros.git
```

git cloneする際には~/catkin_ws/srcディレクトリ内で実行するようにしてください。

問題なくダウンロードできていれば以下のようなログが表示されます。
```
Cloning into 'raspimouse_sim'...
remote: Counting objects: 73, done.
remote: Compressing objects: 100% (60/60), done.
remote: Total 73 (delta 9), reused 73 (delta 9), pack-reused 0
Unpacking objects: 100% (73/73), done.
Checking connectivity... done.
```

ビルドします。

```
(cd ~/catkin_ws && catkin_make) && source ~/catkin_ws/devel/setup.bash
```

続いてraspimouse_simを[GitHub](https://github.com/rt-net/raspimouse_sim.git)からダウンロードします。

Gitが使える環境であれば以下のコマンドでダウンロードすることが可能です。

```
git clone https://github.com/rt-net/raspimouse_sim.git
```

先ほどと同様にgit cloneする際には~/catkin_ws/srcディレクトリ内で実行するようにしてください。

パッケージダウンロード後はビルドします。

```
(cd ~/catkin_ws && catkin_make) && source ~/catkin_ws/devel/setup.bash
```

これらのコマンドをまとめると、以下のようになります。

```
sudo apt-get update
sudo apt-get install ros-indigo-desktop-full ros-indigo-gazebo-ros-control ros-indigo-ros-controllers
cd ~/catkin_ws/src
git clone https://github.com/ryuichiueda/raspimouse_ros.git
(cd ~/catkin_ws && catkin_make) && source ~/catkin_ws/devel/setup.bash
git clone https://github.com/rt-net/raspimouse_sim.git
(cd ~/catkin_ws && catkin_make) && source ~/catkin_ws/devel/setup.bash
```

## Trubleshooting

### catkin_makeに失敗する

```
$ catkin_make
Base path: /home/ubuntu/catkin_ws
Source space: /home/ubuntu/catkin_ws/src
Build space: /home/ubuntu/catkin_ws/build
Devel space: /home/ubuntu/catkin_ws/devel
Install space: /home/ubuntu/catkin_ws/install
####
#### Running command: "make cmake_check_build_system" in "/home/ubuntu/catkin_ws/build"
####
####
#### Running command: "make -j8 -l8" in "/home/ubuntu/catkin_ws/build"
####
```
上記のようになにもビルドせず、目的のパッケージのcatkin_makeに失敗する場合があります。

[ROSトラブルシューティング#catkin_make-failed](trubleshooting-ros#catkin_make-failed)をご覧ください。