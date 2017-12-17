# ROSを介さずに動かす
ROSを介さずGazebo上のロボットを動かします。

`raspimouse_control`の`scripts`ディレクトリの中にある[`virtual_motors.py`](https://github.com/rt-net/raspimouse_sim/blob/indigo-devel/raspimouse_control/scripts/virtual_motors.py)を使用します。

こちらがPythonで記述されているsimulatorのRaspimouseのmotor動作ファイルです。

```
rosrun raspimouse_control virtual_motors.py
```
すると、以下のように表示されます。
```
[ERROR] [1513340015.968574]: not enpowered
```
これは、motorが通電していないことを示しています。

motorが通電している場合、*ピコ*という音の後に、以下の表記に変わります。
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


