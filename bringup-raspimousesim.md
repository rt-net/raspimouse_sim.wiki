# Raspberry Pi Mouse Simulatorの起動方法

まずはじめにシミュレータを起動するために環境を用意する必要があります。

セットアップ方法については[Gazebo用Raspberry Pi Mouseのセットアップ](preparation-gazebo)をご覧ください。

`roscore`とベースシステムを起動します。`roscore`とベースシステムは同じTerminalのウィンドウでは起動できません。
今回の例では`roscore`をバックグラウンドで起動しています。

screenやtmuxなどのターミナルマルチプレクサを使用する方法やTerminalを別ウィンドウで新たに開く方法もあります。

```
roscore &
roslaunch raspimouse_gazebo raspimouse_with_samplemaze.launch
```

`raspimouse_with_samplemaze.launch`では3x3の簡易迷路が環境として指定されています。

この状態でROSのノードが準備出来ました。
以上で準備完了です。

[GitHub](https://github.com/rt-net/raspimouse_sim)にはシミュレーション環境として床だけの空間も公開してありますので興味のある方は試してみてください。
チュートリアルではこちらのファイルを使用する方法についても説明しています。

ノードについては[ROS Wiki](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes)に説明がありますのでそちらをご覧ください。

サンプルプログラムを実行する方法は[キーボードでTeleop](tutorial-teleop-keyboard-raspimousesim)をご覧ください。