# Quick Start

```
roscd raspimouse_control/scripts/
bash gen_dev_file.sh
roslaunch raspimouse_gazebo raspimouse_with_samplemaze.launch
```
これは1行目で`raspimouse_sim`にある`raspimouse_control`の中の`scripts`に移動しています。

2行目で`gen_dev_file.sh`というスクリプトを実行してます。これは`dev`ディレクトリの直下にデバイスファイルを作ります。

`gen_dev_file.sh`一度実行していて、すでにデバイスファイルがある場合は、行わなくて大丈夫です。

3行目でGazeboを起動しています。

チュートリアルと詳細なセットアップ方法は[Wiki](https://github.com/rt-net/raspimouse_sim/wiki)にまとめています。
