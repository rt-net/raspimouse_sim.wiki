# ラズパイマウスを動かす
Gazebo上のラズパイマウスを動かします。

`raspimouse_control`の`scripts`ディレクトリの中にある[`virtual_motors.py`](https://github.com/rt-net/raspimouse_sim/blob/indigo-devel/raspimouse_control/scripts/virtual_motors.py)を使用しています。


## Gazeboを起動
まずGazeboを起動させます。
```
roslaunch raspimouse_gazebo raspimouse_with_samplemaze.launch
```
すると、以下のように表示されます。
```
[ERROR] [1513340015.968574]: not enpowered
```
これは、motorが通電していないことを示しています。

motorが通電している場合、**ピコ**という音がなります。(効果音は[効果音ラボ]さん(https://soundeffect-lab.info/)からお借りしました。

motorが通電しているかどうかは以下のコマンドで確認できます。
```
cd ~/../../dev/
cat rtmotoren0
```
2行目まで実行したとき、0が出力されたら通電しておらず、１が出力されたら通電しています。

motorが通電していないと、ラズパイマウスは動きません。

## ラズパイマウスを動かす
ROSを介さずSimulator上のラズパイマウスを動かすことができます。

それでは動かしていきます。
```
cd ~/../../dev/
echo 200 > rtmotor_raw_l0
echo -200 > rtmotor_raw_r0
```
まず1行目は`dev`ディレクトリに移動しています。

2行目はleft motorに順方向に200Hz与えています。

3行目はright motorに逆方向に200Hz与えています。

3行目まで実行したとき、ラズパイマウスがその場で回転していたら正しく実行できています。

## Trubleshooting
### Gazeboが重い
### Gazeboが起動しない
[ROSトラブルシューティング#master-may-not-be-running-yet](https://github.com/rt-net/raspimouse_sim/wiki/troubleshooting-ros)をご覧ください。


