# Quick Start

raspimouse_simを以下のコマンドでインストールします。

```
bash -exv -c "$(curl -sSfL https://git.io/raspimouse-sim-installer)"
```

raspimouse_simのインストール後、以下のコマンドでシミュレータを起動します。

```
roslaunch raspimouse_gazebo raspimouse_with_samplemaze.launch
```

![](./images/raspimouse_samplemaze.png)

## 解説

コマンド`roslaunch raspimouse_gazebo raspimouse_with_samplemaze.launch`ではGazeboを起動し、サンプル迷路上にRaspberry Pi Mouseを配置するlaunchファイルを呼び出しています。

チュートリアルと詳細なセットアップ方法は[Wiki](https://github.com/rt-net/raspimouse_sim/wiki)にまとめています。
