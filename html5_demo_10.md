= WebAPI Document - GUIソリューション - プラクティス#10 =

'''定期経路の取得用にコールバック関数を追加'''

今回のプラクティスでは、定期控除用の文字列を取得する機能を追加します。[[br]]
また、第1経路を自動的にテキストエリアへセットするようにコールバック関数を設定します。[[br]]

1. 探索実行時のコールバック関数を追加します。

{{{
/*
 * 探索実行時のコールバック
 */
function result(isSuccess){
  if(!isSuccess){
    alert("探索結果が取得できませんでした");
  }else{
    document.getElementById("passRoute").value = resultApp.getTeiki();
  }
}
}}}

2. 探索実行時に呼び出される関数を渡します。

{{{
//探索直後に呼び出すように変更
resultApp.search(searchWord,conditonApp.PRICE_TEIKI,result);
}}}

3. 定期券の文字列をセットするためのテキストボックスを追加します。

{{{
//定期券の表示に変更
定期区間：<input type="text" id="passRoute" size="80">
}}}
