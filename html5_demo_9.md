= WebAPI Document - GUIソリューション - プラクティス#9 =

'''定期券を求めるための処理を追加'''

今回のプラクティスでは、表示される運賃を定期券の金額に変更します。[[br]]
また、定期券として扱うためには探索種別を"平均"に固定する必要があるため、併せて探索種別の固定を行います。[[br]]
なお、駅すぱあとにて定期控除を行うことを前提として、入力も鉄道駅のみとします。[[br]]

1. 日付入力は平均のみ指定可能にします。

{{{
dateTimeApp.dispDateTime(dateTimeApp.SEARCHTYPE_PLAIN);
}}}

2. 駅名入力は鉄道駅のみとします。

{{{
stationApp1.setConfigure("type",stationApp1.TYPE_TRAIN);
stationApp2.setConfigure("type",stationApp2.TYPE_TRAIN);
}}}

3. 定期券の金額表示に変更します。

{{{
//定期券の表示に変更
resultApp.search(searchWord,conditonApp.PRICE_TEIKI);
}}}
