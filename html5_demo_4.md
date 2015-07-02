= WebAPI Document - GUIソリューション - プラクティス#4 =

'''駅名入力パーツを2つに増やす'''

今回のプラクティスでは前回追加した駅名入力パーツを2つにして出発地と目的地の2か所を入力できるようにします。

1. パーツのグローバル変数を追加します。

{{{
var stationApp2;// 駅名入力パーツ#2
}}}

 ※1つ目の駅名入力パーツとは異なる変数名を設定します。

2. 初期化用のスクリプトを追加します。

{{{
// 駅名入力パーツ#2初期化
stationApp2 = new expGuiStation(document.getElementById("station2"));
stationApp2.dispStation();
}}}

3. HTMLに駅名入力パーツを表示するdivタグを追加します。

{{{
目的地
<div id="station2" style="width:100%;"></div>
}}}
