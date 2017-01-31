# Raspberry Pi Mouseの起動方法

`raspimouse_ros` を使用します。インストール方法は[Raspberry Piセットアップ](preparation-raspberrypi)をご覧ください。

Raspberry Piにsshでログインします。

まずはroscoreをバックグラウンドで起動します。

```
roscore &
```

ベースシステムを起動します。

```
roslaunch raspimouse_ros raspimouse.launch 
```

この状態でROSのノードが準備出来ました。
以上で準備完了です。

ノードについては[ROS Wiki](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes)に説明がありますのでそちらをご覧ください。

サンプルプログラムを実行する方法は[Raspberry Pi Mouseの動作確認](tutorial-operation-check-raspimouse)をご覧ください。