# Raspberry Pi Mouse Simulatorのインストール方法(Ubuntu Trusty)

Ubuntu 14.04 および　ROS Indigoのサポートは終了しています。

以下のドキュメントの更新も終了しているため掲載されている情報は古い可能性があります。

GazeboでRaspberry Pi Mouseをシミュレーションするためのセットアップ方法

__Ubuntu 16.04を使用している場合は[Raspberry Pi Mouse Simulatorのインストール方法(Ubuntu Xenial)](how_to_install_simulator_xenial)をご覧ください。__

## 概要

Gazebo上でRaspberry Pi Mouseをシミュレートできるようにするため、以下のソフトウェアをインストールします。

* ROS Indigo
* Gazebo 2.x (ROSとともにインストール)
* [rt-net/raspimouse_sim](https://github.com/rt-net/raspimouse_sim)

### 動作確認済み環境

* Ubuntu Desktop 14.04 LTS 64bit

## 手順

以下の手順でインストール作業を進めていきます。

1. ROSをインストール
1. `catkin_ws`を準備
1. [rt-net/raspimouse_sim](https://github.com/rt-net/raspimouse_sim)をインストール

* [Tiryoh/ros_setup_scripts_Ubuntu14.04_desktop](https://github.com/Tiryoh/ros_setup_scripts_Ubuntu14.04_desktop)を使用
* [ryuichiueda/raspimouse_sim_installer](https://github.com/ryuichiueda/raspimouse_sim_installer)を使用

必要なコマンドをまとめると、以下のようになります。

```
sudo apt-get update
sudo apt-get install -y curl
bash -c "$(curl -SsfL https://git.io/ros-indigo-desktop)"
source ~/.bashrc
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_init_workspace src
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
catkin_make && source ~/catkin_ws/devel/setup.bash
bash -exv -c "$(curl -SsfL https://git.io/raspimouse-sim-installer)"
source ~/.bashrc
```

## コマンド解説

### ROSのインストール

今回はROSのインストールに[ryuichiueda/ros_setup_scripts_Ubuntu14.04_server](https://github.com/ryuichiueda/ros_setup_scripts_Ubuntu14.04_server)を改良した[Tiryoh/ros_setup_scripts_Ubuntu14.04_desktop](https://github.com/Tiryoh/ros_setup_scripts_Ubuntu14.04_desktop)を使用します。

インストーラを使用するに当たり、まずは以下のコマンドでパッケージマネージャ(apt)のパッケージリストを最新版にし、curlをインストールします。1行ずつ実行してください。

```
sudo apt-get update
sudo apt-get install -y curl
```

次にインストーラを実行します。
```
bash -c "$(curl -SsfL https://git.io/ros-indigo-desktop)"
```

最終的に以下のログが出ていればインストール成功です。

```
***INSTRUCTION*****************
* do the following command    *
* $ source ~/.bashrc          *
* after that, try             *
* $ LANG=C roscore            *
*******************************
```

ROSのインストールについて詳しく調べたい場合は[ROS Wiki](http://wiki.ros.org/indigo/Installation/Ubuntu)をご覧ください。

このインストーラを使ってapt-getでインストールするパッケージは以下の通りです。

* ros-indigo-desktop-full
* ros-indigo-gazebo-ros-control
* ros-indigo-ros-controllers

### `catkin_ws`の準備

ROSのパッケージを保存するためのワークスペースを用意します。1行ずつ実行してください。

```
source ~/.bashrc
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_init_workspace src
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
catkin_make && source ~/catkin_ws/devel/setup.bash
```

### [rt-net/raspimouse_sim](https://github.com/rt-net/raspimouse_sim)のインストール

インストーラを実行します。

```
bash -exv -c "$(curl -SsfL https://git.io/raspimouse-sim-installer)"
```

最終的に以下のログが出ていればインストール成功です。

```
###HOW TO VERIFY###
# roslaunch raspimouse_gazebo raspimouse_with_samplemaze.launch
# rosrun raspimouse_control controller_vel_publisher.py
```

raspimouse_simの実行にはraspimouse_rosのファイルが必要になります。

このインストーラでは[ryuichiueda/raspimouse_ros](https://github.com/ryuichiueda/raspimouse_ros)と[rt-net/raspimouse_sim](https://github.com/rt-net/raspimouse_sim.git)をダウンロードし、それぞれビルドしています。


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

`setup.bash`を再読み込みしてからcatkin_makeしてみてください。

詳しくは[ROSトラブルシューティング#catkin_make-failed](troubleshooting#catkin_make-failed)をご覧ください。
