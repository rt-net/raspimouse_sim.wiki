# シミュレータ上のラズパイマウスを動かす方法 Part1

## ラズパイマウスを動かすまでの流れ
シミュレータ上のラズパイマウスを動かす方法を複数回に分けて操作をしていきます。

1. [距離センサから値を読み取る](https://github.com/rt-net/raspimouse_sim/wiki/how_to_control_raspimouse_on_sim_1)←今ここ
2. [モータを動かし方](https://github.com/rt-net/raspimouse_sim/wiki/how_to_control_raspimouse_on_sim_2)
3. [実際にラズパイマウスを動かす](https://github.com/rt-net/raspimouse_sim/wiki/how_to_control_raspimouse_on_sim_3)
4. [コントローラでラズパイマウスを動かす](https://github.com/rt-net/raspimouse_sim/wiki/how_to_control_raspimouse_on_sim_4)

Part1では距離センサについてです。

`raspimouse_control`の`scripts`ディレクトリの中にある[`virtual_led_sensors.py`](https://github.com/rt-net/raspimouse_sim/blob/indigo-devel/raspimouse_control/scripts/virtual_led_sensors.py)を使用しています。

まず、[Raspberry Pi Mouse Simulatorの起動](how_to_use_raspimouse_sim)に従い、Gazeboを起動します。

Gazeboが起動できたのを確認したら、2枚目のウィンドウで以下のコマンドを入力します。

```
cat /dev/rtlightsensor0
```

この時、以下の画像のように`37 65 516 36`というバラバラの値が出てきていれば、正常に距離センサが動作しています。
![](./images/cat_rtlightsensor0.png)

距離センサの値`37 65 516 36`は、左から`①　②　③　④`とすると、以下の画像のように対応しています。
![](./images/raspimouse_sim_lightsensors.png)

起動したとき、ラスパイマウスの初期位置は以下の画像のようになっています。

距離センサはものとの距離が短いほど値が大きくなります。③番のセンサが左側の壁を感知しているため、一番値が大きくなっています。
![](./images/lightsensors_sample.png)

## Trubleshooting
### Gazeboの動作が重い
Simulator上のラズパイマウスの動きがカクカクしてしまうことがあります。

### rtlightsensorについてのエラー
```
[ERROR] [1515648685.827463, 0.414000]: failed to open rtlightsensor0
```
上記のエラーが繰り返し出る場合、デバイスファイルが無いことがあります。

[ROSトラブルシューティング](https://github.com/rt-net/raspimouse_sim/wiki/troubleshooting-ros)をご覧ください。
