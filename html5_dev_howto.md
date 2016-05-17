# GUI開発手順

## 大まかに下記の流れで修正を行います。

1. VisualStudioCodeのインストール
1. VisualStudioCodeの設定
1. githubからクローン
1. ブランチを作る
1. コードを修正する
1. テストを行う
1. バージョン表記の変更
1. pushする
1. プルリクを出す

***

## VisualStudioCodeのインストール

1. VisualStudioCodeをダウンロード  
https://www.visualstudio.com/ja-jp/products/code-vs.aspx
1. Windowsの場合はインストール  
※Macの場合はzipを解凍するだけでOK

### VisualStudioCodeを使う理由

* インデントやコードの書き方がばらばらになるのを防ぐため、統一したIDEがあった方が良い
* WindowsやMacなど、異なる環境でも動くIDEが欲しい
* 無料！

***

## VisualStudioCodeの設定

1. VisualStudioCodeを起動
1. ファイル/基本設定/ユーザー設定を選択
1. settings.jsonに下記を記入
```
{
    "editor.formatOnType": true
}
```

***

## githubからクローン

適当なディレクトリにdev-GUIリポジトリをCloneする  
https://github.com/EkispertWebService/dev-GUI

***

## ブランチを作る

dev-GUIをクローンするとおそらくmasterブランチになっているので、適当なブランチを作成する  
```
git checkout -b fix_xxx
```

***

## コードを修正する

1. VisualStudioCodeを起動
1. 「ファイル/フォルダーを開く」を選択
1. githubからクローンしたフォルダを選択  
※おそらくこの時点でID/パスワードの入力が出ます
1. 修正したいファイルを開いてコードを書く
1. ファイルを保存

***

## テストを行う

GUIは単体で実行できないため、あらかじめApacheやIISなどでローカルのファイルをブラウザ経由で見れるようにします

1. debugディレクトリへアクセスする  
例：http://localhost/dev-GUI/sample-code/debug/
1. 「全機能」などを利用してブラウザ経由でチェックする  
※必要に応じてブラウザの開発ツールを利用

もし、バグが見つかったら修正した後、もう一度チェックしてエラーが無いようにします

***

## バージョン表記の変更

作業ファイル内に修正を行ったファイル一覧があるため、それぞれのファイルのヘッダにあるバージョン情報を書き換え

```
/**
 *  駅すぱあと Web サービス
 *  探索条件パーツ
 *  サンプルコード
 *  https://github.com/EkispertWebService/GUI
 *  
 *  Version:2016-05-17
 *  
 *  Copyright (C) Val Laboratory Corporation. All rights reserved.
 **/
```

***

## pushする

1. 分かりやすいコメントを書いてコミット
1. 作成したブランチをgithubにpush

***

## プルリクを出す

1. ブランチ一覧を表示  
https://github.com/EkispertWebService/dev-GUI/branches
1. masterに対してプルリクを発行
1. あとは別の人がマージしてくれるのを待つ