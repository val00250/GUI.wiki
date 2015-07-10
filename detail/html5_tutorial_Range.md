= WebAPI Document - GUIソリューション - チュートリアル =

 * '''範囲探索'''

 指定した駅から指定の所要時間以内で移動できる駅リストを取得します。
 なお、移動時間は最小10～最大200分の間で指定します。
 また、所要時間は平均の移動時間となります。

 ''インクルード''
{{{
<script type="text/javascript" src="expGuiRange.js?key=keycode"></script>
}}}

 ''サンプルコード''
{{{
<html>
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=shift_jis" />
    <title>
    Webサービスサンプル
    </title>
    <script type="text/javascript" src="expGuiRange.js?key=keycode">
    </script>
    <script type="text/javascript">
      <!--
var stationRange;
/*
 * パーツを初期化
 */
function init(){
  // 範囲探索
  stationRange = new expGuiRange();
  stationRange.setConfigure("type",stationRange.TYPE_TRAIN);
  stationRange.searchStation('東京',10,setStationList);
}
/*
 * 駅リスト取得のコールバック
 */
function setStationList(isSuccess){
  if(!isSuccess){
    alert("駅が見つかりませんでした");
  }else{
    // 駅リストの出力
    alert(stationRange.getStationList());
  }
}
// -->
    </script>
  </head>
  <body onLoad="Javascript:init();">
  </body>
</html>
}}}

[wiki:flash_html5 戻る]
