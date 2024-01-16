<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
    <h1>coco-anntatorの使い方</h1>
  <h2>環境構築</h2>
  <p>事前準備
  <br>参考サイト：https://www.python.jp/install/anaconda/windows/install.html</p>
  <p>1.anacondaのパッケージをインストールする
  <br>anaconda Powershell..開いて，仮想環境作成
  <br>$conda create --name co-anno python=3.9　#pythonが実行できる環境作る
  <br>--name {お好みの名前}
  <br>$conda activate co-anno ＃conda環境有効化
  <br>$conda deactivate co-anno ＃conda環境を終了するときは
  </p>
  <p>参考サイト：https://qiita.com/PoodleMaster/items/39830656d69d34a39f34</p>
  <p>2.WLS2(Ubuntu20)とDocker Desktopをインストールする
  <br>参考：https://qiita.com/PoodleMaster/items/75edc1744b0a4986c1c8
  <br>wsl2参考：https://and-engineer.com/articles/Y-LnkhAAACUAb9Z9
  <bi>Docker Desktopはとりあえずインストールできたら良い
  <br>とりあえず，WLS2(Ubuntu20)とDocker Desktopをインストールできたらanaconda Powershell上でdockerが使えるようになったか確認
  <br>$conda activate co-anno ＃conda環境有効化
  <br>$docker -v #Docker version 20.10.5, build 55c4c88のようなものがかえってきたらOK！
  <br>$docker-compose -v docker-compose version 1.29.0, build 07737305 #同様に確認
  </p>
  <p>3.アノテーションツール，coco-annotatorをインストールする
  <br>参考：https://qiita.com/PoodleMaster/items/75edc1744b0a4986c1c8
  <br>どこでもよいので作業ディレクトリの作成，例Users/work_dir
  <br>$cd work_dir #作業ディレクトリに移動
  <br>$conda activate co-anno ＃conda環境有効化
  <br>$git clone https://github.com/jsbroks/coco-annotator　#git cloneコマンドでクローンを作成。
  <br>$cd coco-annotator/ #カレントディレクトリをcoco-annotatorへ移動
  <br>$docker-compose up #docker-composeコマンドで、コンテナをまとめて立ち上げ
  <br>***事前にdocker desktopを立ち上げておく
  <br>***立ち上げて以降，docker desktopを起動し，coco-annotatorのコンテナをrunするとすぐ作業ができる。
  <br>ブラウザから[http://localhost:5000]へ接続し，起動したら、ユーザ名、パスワードを入力して、ユーザ登録[Registar]する
  <br>
  <br>
  <br>
  <br>
  </p>
  <img alt="タイトル" src="https://github.com/is-asao-kdl/example/wiki/img/any.png" />
</body>
</html>