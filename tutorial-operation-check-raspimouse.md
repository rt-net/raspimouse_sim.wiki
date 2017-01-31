# Raspberry Pi Mouseの動作確認
`raspimouse_ros` を使用して動作確認を行います。

Raspberry Piにsshでログインします。

まずはroscoreをバックグラウンドで起動します。

```
roscore &
```

ベースシステムを起動します。

```
roslaunch raspimouse_ros raspimouse.launch 
```

次にチェックスクリプトを実行します。
チェックスクリプトはベースシステムを起動したウィンドウではそのまま起動することはできません。

ですから、screenやtmuxなどのターミナルマルチプレクサを使用するか、別のウィンドウで同じRaspberry Piにsshでログインします。

```
rosrun raspimouse_ros check_driver_io.py 
```

チェックスクリプト実行後、エラーが発生することなく以下の画像のようにswitchとlightsensorsの値が出力されればチェックは完了です。
![](http://products.rt-net.jp/micromouse/wp-content/uploads/sites/3/2016/08/IMG_0184.jpg)

次は[サンプルプログラムの実行](tutorial-run-sample-raspimouse)です。