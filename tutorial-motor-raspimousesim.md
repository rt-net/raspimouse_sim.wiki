# ROSを介さずにロボットを動かす
ROSを介さずGazebo上のロボットを動かします。

`raspimouse_control`の`scripts`ディレクトリの中にある[`virtual_motors.py`](https://github.com/rt-net/raspimouse_sim/blob/indigo-devel/raspimouse_control/scripts/virtual_motors.py)を使用します。

こちらがPythonで記述されているsimulatorのRaspimouseのmotor動作ファイルです。

motorに値を送るファイルが起動している状態で、別のTerminalウィンドウにて以下のように実行します。
```
rosrun raspimouse_control virtual_motors.py
```
すると、以下のように表示されます。
```
[ERROR] [1513340015.968574]: not enpowered
```
これは、motorが通電していないことを示しています。

motorが通電している場合、**ピコ**という音の後に、以下の表記に変わります。
```
angular: 
  x: 0.0
  y: 0.0
  z: 0.0
linear: 
  x: 0.0
  y: 0.0
  z: 0.0
```
## Gazeboの動作が重い場合
GazeboのWouldにあるsceneをクリックします。
![](./images/tutorial/gazebo1.png)

次にPropertyにあるshadowsがTrueになっているため、チェックを外しFalseにします。
![](./images/tutorial/gazebo2.png)

## Trubleshooting
### virtual_motorsが起動しない
```
Unable to register with master node [http://localhost:11311]: master may not be running yet. Will keep trying.
```
上記のようなメッセージが出て、動作しない事があります。

[ROSトラブルシューティング#master-may-not-be-running-yet](https://github.com/rt-net/raspimouse_sim/wiki/troubleshooting-ros)をご覧ください。


