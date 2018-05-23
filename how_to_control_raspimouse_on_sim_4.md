# シミュレータ上のラズパイマウスを動かす方法 Part4
## ラズパイマウスを動かすまでの流れ
1. [距離センサから値を読み取る](https://github.com/rt-net/raspimouse_sim/wiki/how_to_control_raspimouse_on_sim_1)
2. [モータを動かし方](https://github.com/rt-net/raspimouse_sim/wiki/how_to_control_raspimouse_on_sim_2)
3. [実際にラズパイマウスを動かす](https://github.com/rt-net/raspimouse_sim/wiki/how_to_control_raspimouse_on_sim_3)
4. [コントローラでラズパイマウスを動かす](https://github.com/rt-net/raspimouse_sim/wiki/how_to_control_raspimouse_on_sim_4)←今ここ

part4ではコントローラでラズパイマウスを動かします。

## 前準備
コントローラで動かすために、[Ryo Okazaki](https://github.com/zaki0929)さんの[`raspimouse_game_controller`](https://github.com/zaki0929/raspimouse_game_controller)を使用させていただきます。

```
git clone git@github.com:zaki0929/raspimouse_game_controller.git
cd ~/catkin_ws
catkin_make
```

次にコントローラを扱うために必要な`joy_node`をインストールします。すでに`joy_node`をインストールしている場合は行わなくて大丈夫です。

```
sudo apt install ros-kinetic-joy
```

以上で準備完了です。

## コントローラでラズパイマウスを動かす
今回は**Logicool Wireless Gamepad F710**を使用します。

詳しくは[`raspimouse_game_controller`](https://github.com/zaki0929/raspimouse_game_controller)の[README](https://github.com/zaki0929/raspimouse_game_controller/blob/master/README.md)をご覧下さい。

まず、前回と同様に[Raspberry Pi Mouse Simulatorの起動](how_to_use_raspimouse_sim)に従い、Gazeboを起動します。

別のターミナルで、以下のコマンドを実行します。

このコマンドが、コントローラでラズパイマウスを動かすときに使用するコマンドです。実行すると自動的にモータが通電します。

```
roslaunch raspimouse_gamepad_control run_with_base_nodes.launch
```

次に、コントローラの上のスイッチが**D**の方に傾いていて、MODEのランプが**付いている**ことを確認します。

![](./images/logicool_mode.JPG)

操作するときは**X**を押しながら、左の**十字キー**を押します。
![](./images/logicool_how_to_use.JPG)


## コントローラを使用している様子：
![](./images/raspi_sim_logicool.gif)

## Trubleshooting
### joy_nodeについてのエラー
```
[ERROR] [1526893382.851884948]: Couldn't open joystick /dev/input/js0. Will retry every second.
```
上記のエラーが出て、コントローラが反応しないことがあります。

コントローラを接続し直してみて下さい。