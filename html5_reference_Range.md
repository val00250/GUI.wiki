# WebAPI Document - GUIソリューション - リファレンス

## 範囲探索パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiRange() | 路線情報オブジェクトを生成します。<br>var stationRange = new expGuiRange(); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | searchStation(stationName, upperLimit [, listener ]) | なし | 駅と移動にかかる上限値(単位:分)を指定し、範囲探索を行います |
 | getStationList() | string | 駅一覧をカンマ区切りで取得します  |
 | getPointObject(stationName) | object | 駅名を指定し、駅一覧から地点オブジェクトを取得します |
 | setConfigure(name, value) |  なし | 環境設定変更を行います |

 * **地点オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | name | 名称（Read Only） |
 | code | 駅コード（Read Only） |
 | kenCode | 都道府県コード（Read Only） |
 | type | 交通種別（Read Only） |
 | type_detail | より詳細な交通種別（Read Only） |
 | minute | 起点駅からの時間(分)を表す要素（Read Only） |

 ※地点オブジェクトはgetPointObjectの戻り値でのみ定義されます。

 * **環境設定**

 | パラメータ名 | 内容 | デフォルト値 |
 | ------------ | ---- | ------------ |
 | transferCount | 乗り換え回数(int)の指定を行います | 乗り換え回数を考慮しない |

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
