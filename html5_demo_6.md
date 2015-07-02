= WebAPI Document - GUIソリューション - プラクティス#6 =

'''経路表示パーツを追加'''

今回のプラクティスでは、まず経路表示パーツの設置を行います。[[br]]
※実際の経路表示は次のプラクティスにて行います。

1. 経路表示パーツをインクルードします。

{{{
<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCourse.css">
<script type="text/javascript" src="expGuiCourse.js?key=keycode"></script>
}}}

 ※keycodeにはご契約のアクセスキーを設定してください。

2. パーツのグローバル変数を追加します。

{{{
var resultApp;// 経路表示パーツ
}}}

3. 初期化用のスクリプトを追加します。

{{{
// 経路表示パーツ初期化
resultApp = new expGuiCourse(document.getElementById("result"));
}}}

4. HTMLに経路表示パーツを表示するdivタグを追加します。

{{{
<div id="result"></div>
}}}
