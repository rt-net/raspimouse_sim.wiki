# Raspberry Pi Mouse Simulatorの動作確認

## 概要
シミュレータを起動し、画面上にRaspberry Pi Mouseが出現することを確認したいと思います。

## 手順
シミュレータの起動とシミュレータの操作は同じTerminalのウィンドウではできません。
そこで、Terminalをウィンドウを2つ開き、一方でシミュレータを起動、もう一方でシミュレータの操作をします。

![](./images/tutorial/two_terminals.png)

1枚目のウィンドウで以下のコマンドを入力します。

```
rosrun raspimouse_control gen_devfile.sh
```

![](./images/tutorial/launch_roscore.png)

2枚目のウィンドウで以下のコマンドを入力します。

```
roslaunch raspimouse_gazebo raspimouse_with_samplemaze.launch
```

![](./images/tutorial/launch_samplemaze.png)

`raspimouse_with_samplemaze.launch`では3x3の簡易迷路が環境として指定されています。

無事に起動できると以下のような表示になります。

![](./images/tutorial/launch_samplemazegazebo.png)

ほかにもシミュレーション環境として床だけの空間のものを公開しています。

その場合は2枚目のウィンドウで実行したコマンドを以下のコマンドに変更することで実行できます。

```
roslaunch raspimouse_gazebo raspimouse_with_emptyworld.launch
```

この状態でROSのノードが準備出来ました。

次は[キーボードでTeleop](tutorial-teleop-keyboard-raspimousesim)です。
