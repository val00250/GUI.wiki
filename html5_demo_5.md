= WebAPI Document - GUIソリューション - プラクティス#5 =

'''探索条件パーツを追加'''

今回のプラクティスでは探索条件パーツを追加し、探索条件の変更が行えるようにします。

1. 探索条件パーツをインクルードします。

{{{
<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCondition.css">
<script type="text/javascript" src="expGuiCondition.js?key=keycode"></script>
}}}

 ※keycodeにはご契約のアクセスキーを設定してください。

2. パーツのグローバル変数を追加します。

{{{
var conditonApp;// 探索条件パーツ
}}}

3. 初期化用のスクリプトを追加します。

{{{
// 探索条件パーツ初期化
conditonApp = new expGuiCondition(document.getElementById("condition"));
conditonApp.dispCondition();
}}}

4. HTMLに探索条件パーツを表示するdivタグを追加します。

{{{
<div id="condition"></div>
}}}
