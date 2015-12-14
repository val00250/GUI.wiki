# WebAPI Document - GUIソリューション - サンプル

**基本的な探索**

 基本的な駅すぱあとによる経路探索を行います。<br>
 探索条件の変更や定期区間の控除も可能です。<br>
 設定した定期区間はクッキーに保存されます。<br>

**利用方法**

 * *HTMLファイルの作成*

 1. 空のテキストファイルを作成します。

 1. 下記のHTMLサンプルコードを貼り付けます。
 1. _keycode_の部分に弊社発行のアクセスキー(認証キー)記述します。
 1. テキストファイルの文字コードにutf-8を指定し、_任意のファイル名_.htmlで保存します。
 

 * *CSSサンプルコードの作成*

 1. 空のテキストファイルを作成します。

 1. 下記のCSSサンプルコードを貼り付けます。
 1. テキストファイルの文字コードにutf-8を指定し、_sample.css_で保存します。


 * *Webサービス・HTML5サンプルコードのコピー*

 1. 下記のHTML5サンプルコードをGitHubからダウンロードします。

 コピーするパーツ一覧<br>

 *expGuiCondition*
 *expGuiStation*
 *expGuiCondition*
 *expGuiCourse*

 1. 各パーツのjsファイル、expCssディレクトリ、expImagesディレクトリ一式をコピーします。

**HTMLサンプルコード**

	<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN" "http://www.w3.org/TR/REC-html40/loose.dtd">
	<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0//EN" "http://www.w3.org/TR/REC-html40/strict.dtd">
	<html>
	<head>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<meta http-equiv="Pragma" content="no-cache">
	<meta http-equiv="Cache-Control" content="no-cache">
	<meta http-equiv="Expires" content="Thu, 01 Dec 1994 16:00:00 GMT">
	<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=0" />
	<meta name="apple-mobile-web-app-capable" content="yes" />
	<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
	<title>Webサービスサンプル</title>
	<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiDateTime.css">
	<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiStation.css">
	<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCondition.css">
	<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCourse.css">
	<link class="css" rel="stylesheet" type="text/css" href="sample.css">
	<script type="text/javascript" src="../expGuiDateTime/expGuiDateTime.js?key=keycode" charset="UTF-8"></script>
	<script type="text/javascript" src="../expGuiCondition/expGuiCondition.js?key=keycode" charset="UTF-8"></script>
	<script type="text/javascript" src="../expGuiStation/expGuiStation.js?key=keycode" charset="UTF-8"></script>
	<script type="text/javascript" src="../expGuiCourse/expGuiCourse.js?key=keycode" charset="UTF-8"></script>
	<script type="text/javascript">
	<!--
	    var dateTimeApp;// 日付入力パーツ
	    var stationApp1;// 駅名入力パーツ#1
	    var stationApp2;// 駅名入力パーツ#2
	    var stationApp3;// 駅名入力パーツ#3
	    var conditonApp;// 探索条件パーツ
	    var resultApp;// 経路表示パーツ

	    /**
	     * パーツを初期化
	     */
	    function init(){
	        // 日付入力パーツ初期化
	        dateTimeApp = new expGuiDateTime(document.getElementById("dateTime"));
	        dateTimeApp.dispDateTime();

	        // 駅名入力パーツ#1初期化
	        stationApp1 = new expGuiStation(document.getElementById("station1"));
	        stationApp1.dispStation();

	        // 駅名入力パーツ#2初期化
	        stationApp2 = new expGuiStation(document.getElementById("station2"));
	        stationApp2.dispStation();

	        // 駅名入力パーツ#3初期化
	        stationApp3 = new expGuiStation(document.getElementById("station3"));
	        stationApp3.dispStation();

	        // 探索条件パーツ初期化
	        conditonApp = new expGuiCondition(document.getElementById("condition"));
	        conditonApp.dispCondition();

	        // 経路表示パーツ初期化
	        resultApp = new expGuiCourse(document.getElementById("result"));
	        resultApp.setConfigure("PriceChange",true);// 変更を許可
	        resultApp.setConfigure("PriceChangeRefresh",true);// 再読み込みをオン
	        resultApp.setConfigure("AssignDia",true);
	        resultApp.setConfigure("window",true);

	        // クッキーから情報を復元する
	        if(getCookie("searchType") != ""){
	            dateTimeApp.setSearchType(getCookie("searchType"));
	        }
	        if(getCookie("answerCount") != "" && getCookie("sort") != "" && getCookie("priceType") != "" && getCookie("conditionDetail") != ""){
	            conditonApp.setCondition(getCookie("answerCount"), getCookie("sort"), getCookie("priceType"), getCookie("conditionDetail"));
	        }
	        if(getCookie("station1") != ""){
	            stationApp1.setStation(getCookie("station1"));
	        }
	        if(getCookie("station2") != ""){
	            stationApp2.setStation(getCookie("station2"));
	        }
	        if(getCookie("station3") != ""){
	            stationApp3.setStation(getCookie("station3"));
	        }
	        if(getCookie("passRoute") != ""){
	            document.getElementById("passRoute").value = getCookie("passRoute");
	        }
	    }

	    /**
	    * 探索前に入力チェックを行う
	    */
	    function checkData(teikiFlag){
	        // メッセージの初期化
	        var errorMessage="";
	        // 日付入力パーツのチェック
	        if(!dateTimeApp.checkDate()){
	            errorMessage +="\n日付を正しく入力してください。";
	        }
	        // 駅名入力パーツの空チェック
	        if(stationApp1.getStation() == ""){
	            errorMessage +="\n出発地は必須です。";
	        }
	        // 駅名入力パーツの空チェック
	        if(stationApp2.getStation() == ""){
	            errorMessage +="\n目的地は必須です。";
	        }else{
	            // 駅名同一チェック
	            if(stationApp1.getStation() == stationApp2.getStation()){
	                errorMessage +="\n出発地と目的地が同一です。";
	            }
	        }
	        if(stationApp3.getStation() != ""){
	            // 駅名同一チェック
	            if(stationApp1.getStation() == stationApp3.getStation()){
	                errorMessage +="\n経由地が出発地と同一です。";
	            }else if(stationApp2.getStation() == stationApp3.getStation()){
	                errorMessage +="\n経由地が目的地と同一です。";
	            }
	        }
	        // 定期区間チェック
	        if(teikiFlag){
	            if(document.getElementById("passRoute").value == ""){
	                errorMessage +="\n定期経路が設定されていません。";
	            }
	        }
	        // メッセージ出力
	        if(errorMessage != ""){
	            alert("下記の項目を確認してください。"+errorMessage);
	            return false;
	        }else{
	            return true;
	        }
	    }

	    /**
	    * 探索ボタンの動作
	    */
	    function search(teikiFlag){
	        // 入力値をクッキーに保存
	        setCookie();
	        // 入力チェック後に動作
	        if(checkData(teikiFlag)){
	            // 選択ボタンを解放
	            resultApp.unbind("select");
	            var searchWord = "";
	            // 候補を閉じる
	            stationApp1.closeStationList();
	            stationApp2.closeStationList();
	            stationApp3.closeStationList();
	            // 発着地リストを作成
	            var viaList="";
	            viaList += stationApp1.getStation();
	            if(stationApp3.getStation() != ""){
	            viaList += ":"+ stationApp3.getStation();
	            }
	            viaList += ":"+ stationApp2.getStation();
	            searchWord +="viaList="+viaList;
	            // 探索種別
	            searchWord += '&date='+ dateTimeApp.getDate();
	            switch(dateTimeApp.getSearchType()){
	                case dateTimeApp.SEARCHTYPE_DEPARTURE:// ダイヤ出発
	                    searchWord += '&searchType=departure';
	                    searchWord += '&time='+ dateTimeApp.getTime();
	                    break;
	                case dateTimeApp.SEARCHTYPE_ARRIVAL:// ダイヤ到着
	                    searchWord += '&searchType=arrival';
	                    searchWord += '&time='+ dateTimeApp.getTime();
	                    break;
	                case dateTimeApp.SEARCHTYPE_FIRSTTRAIN:// 始発
	                    searchWord += '&searchType=firstTrain';
	                    break;
	                case dateTimeApp.SEARCHTYPE_LASTTRAIN:// 終電
	                    searchWord += '&searchType=lastTrain';
	                    break;
	                case dateTimeApp.SEARCHTYPE_PLAIN:// 平均
	                    searchWord += '&searchType=plain';
	                    break;
	            }
	            // ソート
	            searchWord += '&sort='+ conditonApp.getSortType();
	            // 探索結果数
	            searchWord += '&answerCount='+ conditonApp.getAnswerCount();
	            // 探索条件
	            searchWord += '&conditionDetail='+ conditonApp.getConditionDetail();
	            // 定期券が存在する場合はセットする
	            if(teikiFlag){
	                searchWord += '&assignDetailRoute='+ document.getElementById("passRoute").value;
	            }
	            // 探索を実行
	            resultApp.search(searchWord,conditonApp.getPriceType(),result);
	        }
	    }

	    /**
	    * 定期券の探索
	    */
	    function searchTeiki(){
	        // 入力値をクッキーに保存
	        setCookie();
	        // 入力チェック後に動作
	        if(checkData(false)){
	            // 定期券なので経路の選択を設置する
	            resultApp.bind("select",selectCourse);
	            var searchWord = "";
	            // 候補を閉じる
	            stationApp1.closeStationList();
	            stationApp2.closeStationList();
	            stationApp3.closeStationList();
	            // 発着地リストを作成
	            var viaList="";
	            viaList += stationApp1.getStation();
	            if(stationApp3.getStation() != ""){
	                viaList += ":"+ stationApp3.getStation();
	            }
	            viaList += ":"+ stationApp2.getStation();
	            searchWord +="viaList="+viaList;
	            // 探索種別
	            searchWord += '&date='+ dateTimeApp.getDate();
	            searchWord += '&searchType=plain';
	            // ソート
	            searchWord += '&sort='+ conditonApp.getSortType();
	            // 探索結果数
	            searchWord += '&answerCount='+ conditonApp.getAnswerCount();
	            // 探索条件
	            searchWord += '&conditionDetail='+ conditonApp.getConditionDetail();
	            // 探索を実行
	            resultApp.search(searchWord,resultApp.PRICE_TEIKI,result);
	        }
	    }

	    /**
	    * 入力内容のクッキーへの保存
	    */
	    function setCookie(){
	        document.cookie = 'searchType=' + encodeURIComponent(dateTimeApp.getSearchType());
	        document.cookie = 'answerCount=' + encodeURIComponent(conditonApp.getAnswerCount());
	        document.cookie = 'sort=' + encodeURIComponent(conditonApp.getSortType());
	        document.cookie = 'priceType=' + encodeURIComponent(conditonApp.getPriceType());
	        document.cookie = 'conditionDetail=' + encodeURIComponent(conditonApp.getConditionDetail());
	        document.cookie = 'station1=' + encodeURIComponent(stationApp1.getStation());
	        document.cookie = 'station2=' + encodeURIComponent(stationApp2.getStation());
	        document.cookie = 'station3=' + encodeURIComponent(stationApp3.getStation());
	        document.cookie = 'passRoute=' + encodeURIComponent(document.getElementById("passRoute").value);
	    }

	    /**
	     * 探索実行時のコールバック関する
	     */
	    function result(isSuccess){
	        if(!isSuccess){
	            alert("探索結果が取得できませんでした");
	        }
	    }

	    /**
	    * 定期文字列を登録
	    */
	    function selectCourse(){
	        var passRoute = resultApp.getTeiki();
	        if(typeof passRoute != 'undefined'){
	            document.getElementById("passRoute").value = passRoute;
	            document.cookie = 'passRoute=' + encodeURIComponent(passRoute);
	        }
	    }

	    /**
	    * 指定のクッキーを取得する
	    */
	    function getCookie(name) {
	        var result = "";
	        var cookieName = name + '=';
	        var allcookies = document.cookie;
	        var position = allcookies.indexOf(cookieName);
	        if (position != -1) {
	            var startIndex = position + cookieName.length;
	            var endIndex = allcookies.indexOf(';', startIndex);
	            if (endIndex == -1) {
	                endIndex = allcookies.length;
	            }
	            result = decodeURIComponent(
	            allcookies.substring(startIndex, endIndex));
	        }
	        return result;
	    }

	    /**
	    * JSONに対応していないブラウザ用のコード
	    */
	    if (!window.JSON) {
	        window.JSON = {
	        parse: function (sJSON) { return eval("(" + sJSON + ")"); },
	        stringify: function (vContent) {
	            if (vContent instanceof Object) {
	            var sOutput = "";
	            if (vContent.constructor === Array) {
	                for (var nId = 0; nId < vContent.length; sOutput += this.stringify(vContent[nId]) + ",", nId++);
	                return "[" + sOutput.substr(0, sOutput.length - 1) + "]";
	            }
	            if (vContent.toString !== Object.prototype.toString) { return "\"" + vContent.toString().replace(/"/g, "\\$&") + "\""; }
	            for (var sProp in vContent) { sOutput += "\"" + sProp.replace(/"/g, "\\$&") + "\":" + this.stringify(vContent[sProp]) + ","; }
	            return "{" + sOutput.substr(0, sOutput.length - 1) + "}";
	            }
	            return typeof vContent === "string" ? "\"" + vContent.replace(/"/g, "\\$&") + "\"" : String(vContent);
	        }
	        };
	    }
	// -->
	</script>
	</head>
	<body onLoad="Javascript:init();">

	    <!-- 日付入力パーツ -->
	    <h3 class="exp_sample_header">出発日</h3>
	    <div id="dateTime"></div>
	    
	    <!-- 探索条件パーツ -->
	    <h3 class="exp_sample_header">探索条件</h3>
	    <div id="condition"></div>

	    <!-- 駅名入力パーツ -->
	    <h3 class="exp_sample_header">地点情報</h3>
	    <div class="exp_sample_title">
	        出発地
	    </div>
	    <div id="station1" style="width:100%;"></div>
	    <div class="exp_sample_title">
	        目的地
	    </div>
	    <div id="station2" style="width:100%;"></div>
	    <div class="exp_sample_title">
	        経由地
	    </div>
	    <div id="station3" style="width:100%;"></div>

	    <br>

	    <!-- 定期設定 -->
	    <h3 class="exp_sample_header">定期経路</h3>
	    <input class="exp_sample_teiki" type="text" id="passRoute" value="">

	    <br><br>

	    <!-- 探索実行ボタン -->
	    <div class="exp_sample_btn_area">
	        <input class="exp_sample_btn" type="button" value="探索" onClick="Javascript:search(false);">
	        <input class="exp_sample_btn" type="button" value="定期区間を控除して探索" onClick="Javascript:search(true);">
	        <input class="exp_sample_btn" type="button" value="定期券を探索" onClick="Javascript:searchTeiki();">
	    </div>

	    <!-- 経路表示パーツ -->
	    <div id="result"></div>

	</body>
	</html>

**CSSサンプルコード**

	@charset "utf-8";
	.exp_sample_title{
	    font-weight: bold;
	    padding:3px 5px;
	    border-color:#0B0099;
	    border-width:0 0 1px 7px;
	    border-style:solid;
	    background:#F8F8F8;
	}
	.exp_sample_teiki{
	    width: 100%;
	    border: 1px solid #a0aab4;
	    border-radius: 5px;
	    -webkit-border-radius: 5px;
	    height: 30px;
	    box-shadow: inset #ececec 0 2px;
	    -moz-box-shadow: inset #ececec 0 2px;
	    background-color: #EAEAEA;
	}
	.exp_sample_btn_area{
	    width: 100%;
	    text-align: center;
	}
	.exp_sample_btn{
	    font-weight: bold;
	    padding: 10px 30px;
	    color: #fff;
	    border-style: none;
	    box-shadow: 2px 2px 3px 1px #666;
	    -moz-box-shadow: 2px 2px 3px 1px #666;
	    -webkit-box-shadow: 2px 2px 3px 1px #666;
	    text-shadow: 1px 1px 2px #000;
	    background-color: #0B0099;
	    -moz-border-radius: 5px;
	    -webkit-border-radius: 5px;
	    border-radius: 5px;
	}
	.exp_sample_btn:hover{
	    opacity: 0.8;
	}
	.exp_sample_simple_btn{
	    font-weight: bold;
	    padding: 5px 10px;
	    color: #fff;
	    border-style: none;
	    text-shadow: 1px 1px 2px #000;
	    background-color: #0B0099;
	    -moz-border-radius: 5px;
	    -webkit-border-radius: 5px;
	    border-radius: 5px;
	}
	.exp_sample_simple_btn:hover{
	    opacity: 0.8;
	}
	.exp_sample_header{
	    position: relative;
	    margin: 0 0 1.5em;
	    padding: 0.5em;
	    background: #001cc1;
	    color: #fff;
	    font-size: 1em;
	    font-weight: bold;
	    border-radius: 5px;
	    -webkit-border-radius: 5px;
	    -moz-border-radius: 5px;
	}
	.exp_sample_header:after{
	    position: absolute;
	    bottom: -15px;
	    left: 5%;
	    margin-left: -15px;
	    border-top: 15px solid #001cc1;
	    border-left: 15px solid transparent;
	    border-right: 15px solid transparent;
	    border-bottom: 0;
	    content: "";
	}
