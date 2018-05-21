# シミュレータ上のラズパイマウスを動かす方法 Part2

part2では実際にモータのデバイスファイルに値を書き込んで、動かします。

`raspimouse_control`の`scripts`ディレクトリの中にある[`virtual_motors.py`](https://github.com/rt-net/raspimouse_sim/blob/indigo-devel/raspimouse_control/scripts/virtual_motors.py)を使用しています。

まず、part1と同様に[Raspberry Pi Mouse Simulatorの起動](how_to_use_raspimouse_sim)に従い、Gazeboを起動します。

## モータの通電
モータを通電させます。

モータが通電していない場合、ラズパイマウスは動きません。

```
echo 1 > /dev/rtmoteren0
```

モータが通電した場合、**ピコ**という音がなります。(効果音は[効果音ラボ](https://soundeffect-lab.info/)さんからお借りしました。)

![](./images/echo_rtmotoren0.png)

モータが通電しているかどうかは以下のコマンドで確認できます。

```
cat /dev/rtmotoren0
```

0が出力されるか、何も出力されないと通電しておらず、１が出力されたら通電しています。

## ラズパイマウスを動かす
ROSを介さずシミュレータ上のラズパイマウスを動かすことができます。

```
echo 200 > /dev/rtmotor_raw_l0
echo -200 > /dev/rtmotor_raw_r0
```

1行目は左モータに順方向に200Hz与えています。

2行目は右モータに逆方向に200Hz与えています。

2行目まで実行したとき、ラズパイマウスがその場で回転していたら正しく実行できています。
![](./images/echo_rtmotor_raw_*.png)
