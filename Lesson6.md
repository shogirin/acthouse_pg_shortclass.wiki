# Ajax(非同期通信)

+ [Ajax(Wikipedia)](http://ja.wikipedia.org/wiki/Ajax)
+ [古くて新しいAjaxの真実を見極める](http://www.atmarkit.co.jp/fwcr/special/ajax01/01.html)

## Ajaxのサンプル
+ googleマップ
+ [jQuery API を使って作った、Ajaxに関するちょっと便利なサンプル集](http://alphasis.info/jquery-api/gyakubiki/ajax/)

## WebAPIとJSON
+ [「Web API」が熱い！](http://www.atmarkit.co.jp/ait/articles/0703/13/news095.html)
+ [JSON](http://www.json.org/json-ja.html)
+ [クロスドメイン制約](http://tutty.info/496)

## 外部API
+ [お天気Webサービス仕様](http://weather.livedoor.com/weather_hacks/webservice)
+ [すべてのビジネスマンに役立つAPI一覧](http://keiei.freee.co.jp/2014/07/10/api/)

javascriptで外部APIを試す際は、以下の内容のphpをサーバーに配置し、クロスドメインのブロックを避ける
```php
<?php
header('Access-Control-Allow-Origin: *');
if(isset($_GET["url"])) echo file_get_contents($_GET["url"]);
```


## 雑談
### 様々な通信技術

+ [SOAP](http://ja.wikipedia.org/wiki/SOAP_%28%E3%83%97%E3%83%AD%E3%83%88%E3%82%B3%E3%83%AB%29)  
XMLベースのRPCプロトコル  
+ [WebSocket](http://ja.wikipedia.org/wiki/WebSocket)  
クライアントとサーバ間で双方向リアルタイム通信を実現する通信プロトコル(TCP)  
[サンプル](http://blog.etsukata.com/2010/10/nodejs-websocket-canvas.html)  
+ [WebRTC](http://ja.wikipedia.org/wiki/WebRTC)  
Webブラウザ上で双方向リアルタイム通信を実現するためのフレームワーク(UDP)  
[WebRTCによるブラウザ間リアルタイム通信はじめの一歩](http://codezine.jp/article/detail/8099)

### セキュリティの掻い摘み
[Webアプリ開発者のためのHTML5セキュリティ入門](http://www.slideshare.net/muneakinishimura/webhtml5-31749532)

### 課題：サンプルプログラムを作ろう:Javascript-LV3
+ [簡易沖縄天気情報](https://github.com/shogirin/acthouse_pg_shortclass/blob/master/practice_js/weatherAPI_Q.html)