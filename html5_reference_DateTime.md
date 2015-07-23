# WebAPI Document - GUIソリューション - リファレンス

## 日付入力パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiDateTime(container) | container の中に日付入力に必要な HTMLElement を生成します。<br>var dateTimeApp = new expGuiDateTime(document.getElementById("dateTime")); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | dispDateTime([定数:探索種別]) | なし | 日付入力パーツを表示します |
 | checkDate() | boolean | 入力された日付が正しいかどうかをチェックします |
 | getDate() | string | 入力された値「yyyymmdd」を取得します |
 | getTime() | string | 入力された値「hh24mi」を取得します |
 | getSearchType() | 定数:探索種別 | 選択された探索種別を取得します |
 | setSearchType(定数:探索種別) | なし | 指定した探索種別に変更します |
 | setDate(yyyymmdd) | なし | 指定した日付に変更します |
 | setTime(hh24mi) | なし | 指定した時間に変更します |
 | openCalendar() | なし | カレンダーを開きます |
 | closeCalendar() |  なし | カレンダーを閉じます |
 | setConfigure(name, value) | なし | 環境設定変更を行います |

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
