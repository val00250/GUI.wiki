# WebAPI Document - GUIソリューション - リファレンス

## ランドマークパーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiLandmark() | ランドマークオブジェクトを生成します。<br>var landmark = new expGuiLandmark(); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | createLandmark(landmarkInterface [, listener ]) | なし | ランドマーク情報を作成します |
 | createLandmarkInterface(name) | object | ランドマーク名を指定し、ランドマーク用地点情報インターフェースを作成します |
 | createLandmarkStationInterface(stationName) | object | 駅名を指定し、ランドマーク用駅情報インターフェースを作成します |
 | getSerializeData() | string | ランドマークのシリアライズデータを取得します |
 | setConfigure(name, value) | なし | 環境設定変更を行います |

 * **landmarkInterface**

 | 書式 | 解説 |
 | ---- | ---- |
 | setName(string) | 名称設定 |
 | getName() | 名称設定値取得 |
 | addStation(stationInterface) | 駅情報オブジェクトを追加します |
 | removeStation(stationName) | 駅情報オブジェクトを削除します |

 ※地点情報インターフェースはcreateLandmarkInterfaceにて生成してください。

 * **landmarkStationInterface**

 | 書式 | 解説 |
 | ---- | ---- |
 | getStation() | 駅設定値取得 |
 | setTime(int) | 所要時間設定 |
 | getTime() | 所要時間設定値取得 |
 | setFare(int) | 運賃設定 |
 | getFare() | 運賃設定値取得 |
 | setTraffic(string) | 移動手段設定 |
 | getTraffic() | 移動手段設定値取得 |
 | setDistance(int) | 距離設定 |
 | getDistance() | 距離設定値取得 |
 | setTeiki1(int) | １ヵ月定期代設定 |
 | getTeiki1() | １ヵ月定期代設定値取得 |
 | setTeiki3(int) | ３ヵ月定期代設定 |
 | getTeiki3() | ３ヵ月定期代設定値取得 |
 | setTeiki6(int) | ６ヵ月定期代設定 |
 | getTeiki6() | ６ヵ月定期代設定値取得 |

 ※駅情報インターフェースはcreateLandmarkStationInterfaceにて生成してください。

## 補足説明

 全パーツ「etConfigure」で参照するAPIのURL、および、対象端末(GUIが含まれるパーツのみ)を制御することが出来ます。<br>
 なお、通常は自動判定されるため、変更の必要はありません。

 * **環境設定**

 | パラメータ名 | 内容 |
 | ------------ | ---- |
 | apiURL | APIのURLを指定します |
 | agent | 指定した端末種別向けのデザインに変更します |

 * **端末種別**

 | 識別子 | 説明 |
 | ------ | ---- |
 | AGENT_PC | PC向けのデザインに変更します |
 | AGENT_PHONE | スマートフォン向けのデザインに変更します |
 | AGENT_TABLET | タブレット向けのデザインに変更します |

 ※端末種別の指定は指定した端末以外を制限するものではありません。
