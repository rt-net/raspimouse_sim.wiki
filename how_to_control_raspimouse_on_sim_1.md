# シミュレータ上のラズパイマウスを動かす方法 Part1

シミュレータ上のラズパイマウスを動かす方法を複数回に分けて操作をしていきます。
Part1では距離センサと

まず、[Raspberry Pi Mouse Simulatorの起動](how_to_use_raspimouse_sim)に従い、Gazeboを起動します。

Gazeboが起動できたのを確認したら、2枚目のウィンドウで以下のコマンドを入力します。

```
cat /dev/rtlightsensor0
```

![](./images/cat_rtlightsensor0.png)
