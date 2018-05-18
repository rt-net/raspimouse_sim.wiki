# シミュレータ上のラズパイマウスを動かす方法 Part1

シミュレータ上のラズパイマウスを動かす方法を複数回に分けて操作をしていきます。
Part1では距離センサについてです。

まず、[Raspberry Pi Mouse Simulatorの起動](how_to_use_raspimouse_sim)に従い、Gazeboを起動します。

Gazeboが起動できたのを確認したら、2枚目のウィンドウで以下のコマンドを入力します。

```
cat /dev/rtlightsensor0
```

この時、以下の画像のように`37 65 516 36`というバラバラの値が出てきていれば、正常に距離センサが動作しています。
![](./images/cat_rtlightsensor0.png)

距離センサの値`37 65 516 36`は、左から`①　②　③　④`とすると、以下の画像のように対応しています。
![](./images/raspimouse_sim_lightsensors.png)

## Trubleshooting
### Gazeboの動作が重い
Simulator上のラズパイマウスの動きがカクカクしてしまうことがあります。

### rtlightsensorについてのエラー
```
[ERROR] [1515648685.827463, 0.414000]: failed to open rtlightsensor0
```
上記のエラーが繰り返し出る場合、デバイスファイルが無いことがあります。

[ROSトラブルシューティング](https://github.com/rt-net/raspimouse_sim/wiki/troubleshooting-ros)をご覧ください。
