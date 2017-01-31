# Raspberry Piのセットアップ

## 動作確認済み環境

* Raspberry Pi 2 model B
* Ubuntu Server 14.04
* ROS Indigo

## インストール
Raspberry Pi 2やRaspberry Pi 3にUbuntuをインストールする方法は[Ubuntu Wiki](https://wiki.ubuntu.com/ARM/RaspberryPi)や[弊社ブログ](http://products.rt-net.jp/micromouse/archives/2985)をご覧ください。

ROSのインストールについては[ROS Wiki](http://wiki.ros.org/indigo/Installation/Ubuntu)をご覧ください。

Raspberry Pi 3へのインストール方法については[弊社ブログ](http://products.rt-net.jp/micromouse/archives/2985)をご覧ください。

apt-getでインストールできる必要なパッケージは以下の通りです。

* ros-indigo-ros-base

追加で必要なROSパッケージは[GitHub](https://github.com/ryuichiueda/raspimouse_ros)で公開しています。

Gitが使用できる環境であれば以下のコマンドでダウンロードすることが可能です。

```
git clone https://github.com/ryuichiueda/raspimouse_ros.git
```

ROSの環境だけではなく、マシンを動かすためのデバイスドライバも必要となります。

そちらも[弊社ブログ](http://products.rt-net.jp/micromouse/archives/3037)をご覧いただき、準備を済ませておいてください。