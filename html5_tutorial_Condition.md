= WebAPI Document - GUIソリューション - チュートリアル =

 * '''探索条件'''

 探索条件を指定することが出来ます。
 また、管理者によりデフォルト値の変更も可能です。

 ''インクルード''
{{{
<script type="text/javascript" src="expGuiCondition.js?key=keycode"></script>
<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCondition.css">
}}}

 ''サンプルコード''
{{{
<html>
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=shift_jis" />
    <title>
    Webサービスサンプル
    </title>
    <link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCondition.css">
    <script type="text/javascript" src="expGuiCondition.js?key=keycode">
    </script>
    <script type="text/javascript">
      <!--
var conditonApp;
/*
 * パーツを初期化
 */
function init(){
  // 日付入力パーツ初期化
  conditonApp = new expGuiCondition(document.getElementById("condition"));
  conditonApp.dispCondition();
}
// -->
    </script>
  </head>
  <body onLoad="Javascript:init();">
    <div id="condition">
    </div>
  </body>
</html>
}}}

 ''画面サンプル(PC)''[[br]]
 [[Image(http://172.17.11.95/exp/doc/img/condition_p1.png,width=300)]][[br]]
 [[Image(http://172.17.11.95/exp/doc/img/condition_p2.png,width=500)]][[br]]
 [[Image(http://172.17.11.95/exp/doc/img/condition_p3.png,width=500)]][[br]]

 ''画面サンプル(スマートフォン)''[[br]]
 [[Image(http://172.17.11.95/exp/doc/img/condition_s1.png,width=200)]][[br]]
 [[Image(http://172.17.11.95/exp/doc/img/condition_s2.png,width=300)]][[br]]

 ''画面サンプル(タブレット)''[[br]]
 [[Image(http://172.17.11.95/exp/doc/img/condition_t1.png,width=600)]][[br]]
 [[Image(http://172.17.11.95/exp/doc/img/condition_t2.png,width=600)]][[br]]

[wiki:flash_html5 戻る]
