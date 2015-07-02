= WebAPI Document - GUIソリューション - プラクティス#3 =

'''駅名入力パーツを追加'''

今回のプラクティスでは駅名入力パーツの設置と動作確認を行います。

1. 駅名入力パーツをインクルードします。

{{{
<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiStation.css">
<script type="text/javascript" src="expGuiStation.js?key=keycode"></script>
}}}

 ※keycodeにはご契約のアクセスキーを設定してください。

2. パーツのグローバル変数を追加します。

{{{
var stationApp1;// 駅名入力パーツ#1
}}}

3. 初期化用のスクリプトを追加します。

{{{
// 駅名入力パーツ#1初期化
stationApp1 = new expGuiStation(document.getElementById("station1"));
stationApp1.dispStation();
}}}

4. HTMLに駅名入力パーツを表示するdivタグを追加します。

{{{
出発地
<div id="station1" style="width:100%;"></div>
}}}
