# サンプルプログラムの実行

## お知らせ
このサンプルプログラムは4x4のクラシックサイズマイクロマウス迷路で実行します。

マイクロマウスのクラシックサイズについては[公益財団法人ニューテクノロジー振興財団ホームページ](http://www.ntf.or.jp/mouse/m_classic.html)をご覧ください。

迷路は弊社にて取り扱っております。[弊社ホームページ](http://www.rt-shop.jp/index.php?main_page=index&cPath=1299_1311)をご覧ください。

## サンプルプログラムの実行
[動作確認](tutorial-operation-check-raspimouse)まで済ませたら、サンプルプログラムを実行してみます。

左手法のサンプルプログラムをワークスペースに保存します。gitを使用する場合は以下のコマンドで実行できます。
```
cd ~/catkin_ws/src
git clone https://github.com/ryuichiueda/raspimouse_lefthand.git
```

パッケージをビルドし、迷路においたあと、以下のコマンドでサンプルのスクリプトを実行します。
パッケージのビルドについては[ROS Wiki](http://wiki.ros.org/catkin/Tutorials/using_a_workspace)をご覧ください。
```
rosrun raspimouse_lefthand lefthand.py
```

センサはモータに大きな問題がなければ左手法で探索を始めると思います。ゴールできるかどうかは迷路次第です(左手法ですので迷路次第ではゴールできない場合もあります)。

アルゴリズムについては[弊社ブログ](http://www.rt-shop.jp/blog/archives/3522)に説明がありますのでそちらをご覧ください。