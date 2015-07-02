= WebAPI Document - GUIソリューション - プラクティス#2 =

'''日付入力パーツを追加'''

今回のプラクティスでは日付入力パーツの設置と動作確認を行います。

1. 日付入力パーツをインクルードします。

{{{
<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiDateTime.css">
<script type="text/javascript" src="expGuiDateTime.js?key=keycode"></script>
}}}

 ※keycodeにはご契約のアクセスキーを設定してください。


2. 初期化用のスクリプトを追加します。

{{{
<script type="text/javascript">
<!--
var dateTimeApp;// 日付入力パーツ
function init(){
  // 日付入力パーツ初期化
  dateTimeApp = new expGuiDateTime(document.getElementById("dateTime"));
  dateTimeApp.dispDateTime();
}
// -->
</script>
}}}

 ※パーツの変数はグローバル化しておくと他の関数からも呼び出せて便利です。

3. HTMLに日付入力パーツを表示するdivタグを追加します。

{{{
<div id="dateTime"></div>
}}}

4. bodyにonLoadを追加します。

{{{
<body onLoad="Javascript:init();">
}}}

