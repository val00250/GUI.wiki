# WebAPI Document - GUIソリューション - リファレンス

## バージョン情報パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiVersion() | 駅情報オブジェクトを生成します。<br>var version = new expGuiVersion(); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | getVersion([, listener ]) | なし | バージョンを取得します |
 | getApiVersion() | string | APIのバージョンを取得します |
 | getEngineVersion() | string | 駅すぱあとエンジンのバージョンを取得します |
 | getVersionList() | Array | 各バージョンオブジェクトを配列で取得します |
 | getCompanyName(companyId) | string | 権利団体の名称を取得します※companyId=2のみ対応 |
 | getCopyrights(companyId) | string | 著作権を取得します※companyId=2のみ対応 |
 | setConfigure(name, value) | なし | 環境設定変更を行います |

 * **バージョンオブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | caption | バージョンの見出し（Read Only） |
 | version | バージョンを表す要素（Read Only） |
 | rangeCaption | 有効期間を表現する文字列（Read Only） |
 | rangeFrom | 有効期間の開始（Read Only） |
 | rangeTo | 有効期間の終了（Read Only） |

 ※バージョンオブジェクトはgetVersionListの戻り値でのみ定義されます。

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
