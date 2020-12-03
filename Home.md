# Raspberry Pi Mouse Simlulator

## 概要

Raspberry Pi Mouse SimulatorはメインボードにRaspberry Piを使った左右独立二輪方式の小型移動プラットフォームロボット、Raspberry Pi Mouseのシミュレータです。

Gazebo上で動きます。ROSとGazeboがインストールされた環境で使用することができます。

![Image from Gyazo](https://i.gyazo.com/5735ee3e2231dfbb89792522e3d037fa.gif)

## 本リポジトリについて

本リポジトリは以下のブランチから構成されています。

* master
* indigo-devel
* kinetic-devel
* melodic-devel
* rpim_book_version

`rpim_book_version`ブランチは書籍「[Raspberry Piで学ぶ ROSロボット入門](https://www.nikkeibp.co.jp/atclpubmkt/book/17/261040/)」で紹介されているバージョンです。
そのほかのブランチはROSのバージョンごとに分けており、'[ros distribution]-devel'となるように命名しています。
例えば、ROS Kineticでは`kinetic-devel`にて動作確認を行っており、それにあわせてREADMEを記述しています。

`master`が開発用のブランチです。PR等はこちらへ出してください。  
その他のEOLでないROSディストリビューションのブランチは`master`からコミットを取り込んでいきます。  
`master`ブランチは過去のROSディストリビューションで動く保証はありませんが、機能追加や不具合修正を行い最新の内容となるようにメンテナンスしています。

```
   C3' <- C6' <- C9' <- [kinetic-devel]
  /                                   C9' <- [melodic-devel]
 /                                   /
C1 <- C2 <- C3 <- C4 <- C5 <- C6 <- C7 <- C8 <- C9 <- [master]
```

## 関連ページ

* Raspberry Pi Mouse公式ページ
  * [Raspberry Pi Mouse | RT MicroMouse](http://products.rt-net.jp/micromouse/raspberry-pi-mouse)

* ROS wiki  
  * [raspimouse_sim - ROS Wiki](http://wiki.ros.org/raspimouse_sim)

## パッケージ

* [パッケージ概要](library_overview)

### 関連パッケージ

* [raspimouse_ros](https://github.com/ryuichiueda/raspimouse_ros)
* [raspimouse_ros_2](https://github.com/ryuichiueda/raspimouse_ros_2)

## QuickStart

* [QuickStart](quickstart)

## 使用方法
### シミュレータのインストールと動作確認

1. [ROSのインストール](how_to_install_ros_xenial)
2. [Raspberry Pi Mouse Simulatorのインストール](how_to_install_simulator_xenial)
3. [Raspberry Pi Mouse Simulatorの起動](how_to_use_raspimouse_sim)

### シミュレータ上のラズパイマウスを動かす方法

4. [シミュレータ上のラズパイマウスを動かす Part1](how_to_control_raspimouse_on_sim_1)
5. [シミュレータ上のラズパイマウスを動かす Part2](how_to_control_raspimouse_on_sim_2)
6. [シミュレータ上のラズパイマウスを動かす Part3](how_to_control_raspimouse_on_sim_3)
7. [シミュレータ上のラズパイマウスを動かす Part4](how_to_control_raspimouse_on_sim_4)

## FAQ

* [ROSのトラブルシューティング](troubleshooting)

