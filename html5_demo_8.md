= WebAPI Document - GUIソリューション - プラクティス#8 =

'''入力チェックを追加'''

前回設置した経路表示パーツでは駅名を入力せずに経路探索を行うとエラーになっていました。[[br]]
今回のプラクティスでは経路探索を行う前の入力チェックを追加して、エラーを回避するようにします。

1. 入力チェック用の関数を用意します。

{{{
/*
 * 探索前に入力チェックを行う
 */
function checkData(){
  // メッセージの初期化
  var errorMessage="";
  if(!dateTimeApp.checkDate()){
    // 日付入力パーツのチェック
    errorMessage +="\n日付を正しく入力してください。";
  }
  if(stationApp1.getStation() == ""){
    // 駅名入力パーツの空チェック
    errorMessage +="\n出発地は必須です。";
  }
  if(stationApp2.getStation() == ""){
    // 駅名入力パーツの空チェック
    errorMessage +="\n目的地は必須です。";
  }else{
    if(stationApp1.getStation() == stationApp2.getStation()){
      // 駅名同一チェック
      errorMessage +="\n出発地と目的地が同一です。";
    }
  }
  if(errorMessage != ""){
    alert("下記の項目を確認してください。"+errorMessage);
    return false;
  }else{
    return true;
  }
}
}}}

 * チェック項目は下記の通りです。
 i. 指定した日付が間違っていないかを確認します。
 i. 出発地が空になっていないかを確認します。
 i. 目的地が空になっていないかを確認します。
 i. 出発地と目的地が同じでないかを確認します。

2. 探索用のスクリプトに入力チェックを追加します。

{{{
  //入力チェック後に動作
  if(checkData()){
    ・・・
  }
}}}
