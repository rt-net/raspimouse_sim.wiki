# シミュレータ上のラズパイマウスを動かす方法 Part3
## ラズパイマウスを動かすまでの流れ
1. [距離センサの値の読み取り方](how_to_control_raspimouse_on_sim_1)
2. [モータを動かし方](how_to_control_raspimouse_on_sim_2)
3. [キーボードを用いたラズパイマウスの動かし方](how_to_control_raspimouse_on_sim_3)←今ここ
4. [コントローラを用いたラズパイマウスの動かし方](how_to_control_raspimouse_on_sim_4)

part3ではキーボードを用いてシミュレータ上のラズパイマウスを動かす方法を紹介します。

キーボードを用いることで、ゲームのように操作できます。

## キーボードでラズパイマウスを動かす
まず、前回と同様に[Raspberry Pi Mouse Simulatorの起動](how_to_use_raspimouse_sim)に従い、Gazeboを起動します。

`raspimouse_control` の `scripts` ディレクトリの中にある [`controller_vel_publisher.py`](https://github.com/rt-net/raspimouse_sim/blob/kinetic-devel/raspimouse_control/scripts/controller_vel_publisher.py) を使用します。

別のターミナルで以下のコマンドを実行します。

```
rosrun raspimouse_control controller_vel_publisher.py
```

すると次のようにキー入力待機状態になります。

```
w: forward, s: backward, a: left, d: right >
```

よくあるゲームの移動方法と同じで `w` で前進、 `s` で後退、 `a` で左へ超信地旋回、 `d` で右へ超信地旋回できます。

![](./images/telop-keyboard.png)

## Trubleshooting

### vel_publisherが起動しない
```
Unable to register with master node [http://127.0.0.1:11311]: master may not be running yet. Will keep trying.
```
上記のようなメッセージが出て、コマンド入力状態にならないことがあります。

[ROSトラブルシューティング#master-may-not-be-running-yet](trubleshooting-ros#master-may-not-be-running-yet)をご覧ください。


