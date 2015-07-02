= WebAPI Document - GUIソリューション - プラクティス#7 =

'''経路探索機能を追加'''

今回のプラクティスでは、前回設置した経路表示パーツを利用して経路探索を行います。

1. 探索用のスクリプトを追加します。

{{{
function search(){
    var searchWord = "";
    // 発着地リストを作成
    searchWord +="viaList="+ stationApp1.getStation() +":"+ stationApp2.getStation();
    // 探索種別
    searchWord += '&searchType='+ dateTimeApp.getSearchType();
    // 日時設定
    searchWord += '&date='+ dateTimeApp.getDate();
    if(dateTimeApp.getSearchType()==dateTimeApp.SEARCHTYPE_DEPARTURE || dateTimeApp.getSearchType()==dateTimeApp.SEARCHTYPE_ARRIVAL){
      searchWord += '&time='+ dateTimeApp.getTime();
    }
    // ソート
    searchWord += '&sort='+ conditonApp.getSortType();
    // 探索結果数
    searchWord += '&answerCount='+ conditonApp.getAnswerCount();
    // 探索条件
    searchWord += '&conditionDetail='+ conditonApp.getConditionDetail();
    // 探索を実行
    resultApp.search(searchWord,conditonApp.getPriceType());
}
}}}

 * 大きな流れは下記になります。

  i. ''探索文字列用の変数を用意します。''
  i. ''viaListに駅名入力パーツから取得した発着駅名をセットします。''
  i. ''searchTypeに日付入力パーツから取得した探索種別をセットします。''
  i. ''dateに日付入力パーツから取得した探索日付をセットします。''
  i. ''searchTypeが出発指定、もしくは、到着指定の場合は時間をセットします。''
  i. ''sortに探索条件パーツから取得したソート順をセットします。''
  i. ''answerCountに探索条件パーツから取得した探索結果数をセットします。''
  i. ''conditionDetailに探索条件パーツから取得した探索条件をセットします。''
  i. ''探索を実行します。''

2. 探索用のスクリプトを実行するためのリンクを追加します。

{{{
<a href="Javascript:search();">このリンクをクリックすることで経路が表示されます</a><br>
}}}
