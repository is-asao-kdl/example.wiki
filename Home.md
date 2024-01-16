<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
  <h2>環境構築</h2>
  <h2>anacondaのパッケージをインストールする</h2>
  <p>
  1.anacondaインストール
  <br>参考サイト：https://www.python.jp/install/anaconda/windows/install.html
  <br>2.anaconda Powershell..開いて，仮想環境作成する
  <br>3.以下コマンド実行
  <pre>$conda create --name co-anno python=3.9　#pythonが実行できる環境作る
$conda activate co-anno ＃conda環境有効化
$conda deactivate co-anno ＃conda環境を終了するときは</pre>
  </p>
  <h2>WLS2(Ubuntu20)とDocker Desktopをインストールする</h2>
  <p>
  1.Docker Desktopインストール
  <br>参考：https://qiita.com/PoodleMaster/items/75edc1744b0a4986c1c8
  <br>***特に設定する必要なし
  <br>2. wsl2インストール
  <br>wsl2参考：https://and-engineer.com/articles/Y-LnkhAAACUAb9Z9
  <br>3.dockerが使えるようになったか確認
  <br>とりあえず，WLS2(Ubuntu20)とDocker Desktopをインストールできたらanaconda Powershell上で以下実行
<pre>$conda activate co-anno ＃conda環境有効化
$docker -v 
Docker version 20.10.5, build 55c4c88の
$docker-compose -v docker-compose version 1.29.0, build 07737305</pre>
  </p>
  <h2>アノテーションツール，coco-annotatorをインストールする</h2>
  <p>
  1．どこでもよいので作業ディレクトリの作成，例Users/work_dir
  <pre>$cd work_dir #作業ディレクトリに移動
  $conda activate co-anno ＃conda環境有効化</pre>

  <br>2．以下コマンド実行して，loneコマンドでクローンを作成,ツールを起動
  <br>参考：https://qiita.com/PoodleMaster/items/75edc1744b0a4986c1c8
  <pre>$git clone https://github.com/jsbroks/coco-annotator　#git cloneコマンドでクローンを作成。
$cd coco-annotator/ #カレントディレクトリをcoco-annotatorへ移動
$docker-compose up #docker-composeコマンドで、コンテナをまとめて立ち上げ</pre>
  <br>***事前にdocker desktopを立ち上げておく
  <br>***立ち上げて以降，docker desktopを起動し，coco-annotatorのコンテナをrunするとすぐ作業ができる。
  <br>3．ツールにアクセス
  <br>ブラウザから[http://localhost:5000]へ接続し，起動したら、ユーザ名、パスワードを入力して、ユーザ登録[Registar]する
  <br>Datasetsにて、[Create]ボタンを押下します。
  <img alt="タイトル" src="https://github.com/is-asao-kdl/example/wiki/img/any.png" />
  <br>Dataset Name：test-wikiと入力します。
  <br>Default Categories：kapibaraと入力し、カテゴリを作成します。
  <br>最後に[Create Dataset]ボタンを押下します。
  <img alt="タイトル" src="https://github.com/is-asao-kdl/example/wiki/img/2.png" />
  <img alt="タイトル" src="https://github.com/is-asao-kdl/example/wiki/img/4.png" />
  <br>
  <br>画像の登録は、エクスプローラから実施します
  <br>画像の置き場所は、「/home/{username}/coco-annotator/datasets/test-wiki」配下となります。
  <br>coco-annotarorの「Scan」ボタン、もしくは「test-wiki」と書かれたところをクリックして、配置した画像データを読み込みます（リロードします）。
  <img alt="タイトル" src="https://github.com/is-asao-kdl/example/wiki/img/5.png" />
  <br>画像にアノテーションを付け終えたら、「DataSets」に戻り,ここで、「︙」をクリックして、「Download COCO」を選択するとローカルPCにダウンロードすることができます。
  <img alt="タイトル" src="https://github.com/is-asao-kdl/example/wiki/img/6.png" />
  </p>
  <h2>アノテーション例</h2>
  <p>
  1．ap-10kというデータセットを参考に骨格のキーポイントをつける
  <br>ap-10:https://github.com/AlexTheBad/AP-10K
  <br>17個のキーポイントをつける。
  <img alt="タイトル" src="https://github.com/is-asao-kdl/example/wiki/img/ap.png" />
  <br>2．キーポイントをつけるための準備
  <br>右上のバーからCategoriesに移動し，[Create]ボタンを押し，editをクリック
  <img alt="タイトル" src="https://github.com/is-asao-kdl/example/wiki/img/7.png" />
  <br>
  <br>
  <br>
  <img alt="タイトル" src="https://github.com/is-asao-kdl/example/wiki/img/8.png" />
  <br>
  <br>
  </p>
</body>
</html>