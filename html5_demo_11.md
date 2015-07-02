= WebAPI Document - GUIソリューション - プラクティス#11 =

'''定期控除を行った経路の取得'''

今回のプラクティスでは、定期区間を考慮した運賃計算を実装します。[[br]]
また、 [wiki:html5_demo_10 プラクティス#10] で取得した定期券の文字列をメモしておき、テキストボックスへセットします。[[br]]

 ※ [wiki:html5_demo_8 プラクティス#8] で作成したコードを基に説明します。

1. [wiki:html5_demo_10 プラクティス#10] で取得した定期券の文字列をテキストボックスにセットします。

{{{
定期区間：<input type="text" id="passRoute" size="80" value="高円寺:ＪＲ中央線快速:Up:新宿:ＪＲ山手線内回り:Down:品川">
}}}

2. 探索文字列に定期券情報をセットします。

{{{
// 定期券情報をセットする
searchWord += '&assignDetailRoute='+ document.getElementById("passRoute").value;
}}}
