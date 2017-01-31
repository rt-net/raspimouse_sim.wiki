# Raspberry Pi Mouse Simulatorの動作確認

`roscore`とベースシステムを起動します。
`roscore`とベースシステムは同じTerminalのウィンドウでは起動できません。

今回の例では`roscore`をバックグラウンドで起動しています。

screenやtmuxなどのターミナルマルチプレクサを使用する方法やTerminalを別ウィンドウで新たに開く方法もあります。

```
roscore &
roslaunch raspimouse_gazebo raspimouse_with_samplemaze.launch
```

`raspimouse_with_samplemaze.launch`では3x3の簡易迷路が環境として指定されています。


[GitHub](https://github.com/rt-net/raspimouse_sim)にはシミュレーション環境として床だけの空間のも公開してあります。

その場合は以下のコマンドで実行できます。

```
roslaunch raspimouse_gazebo raspimouse_with_emptyworld.launch
```

この状態でROSのノードが準備出来ました。

次は[キーボードでTeleop](tutorial-teleop-keyboard-raspimousesim)です。