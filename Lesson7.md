# SPA(シングルページアプリケーション)

画面遷移を行わず完全にクライアントサイドのJavaScriptでコントロールされ、非同期通信などを駆使して、一枚のHTMLでアプリケーションが構成されている状態

## メリット
必要な情報取得のみを非同期通信で行う為、情報の切り替え時に、一度取得した情報を再度取得するような必要がなく、表示の切り替えが早く、一度のサーバー通信の負担を減らす(代わりに通信回数は増える)

## デメリット
クライアントサイドのPCへ処理を任せる機会が多くなり、設計に不備があると、メモリリークなどの問題を発生させる可能性がある。  
JavaScriptである為、ソースを容易に解読でき、安易な設計はセキュリティの不備につながる。  
SEOに重要なクローラーに非同期で表示される情報を認識させるには、工夫が必要。

+ [SPAを構築するときに知っておいた方がいい7つの課題](http://blog.mitsuruog.info/2014/01/spa7.html)
+ [SinglePageApplicationにおける問題点と対応](http://qiita.com/takeshy/items/b7e1b6bd30d12ecb02c6)

# HTML5アプリ
+ http://d.hatena.ne.jp/keyword/HTML5
+ http://html5.imedia-web.net/
+ http://www.atmarkit.co.jp/fwcr/design/index/index_html5app.html

## HTML5埋め込みタグ
+ [embed](http://www.htmq.com/html5/embed.shtml) …… プラグインデータを埋め込む
+ [video](http://www.htmq.com/html5/video.shtml) …… 動画を再生する
+ [audio](http://www.htmq.com/html5/audio.shtml) ……… 音声を再生する
+ [source](http://www.htmq.com/html5/source.shtml) …… 動画や音声などのURLや種類を指定する
+ [canvas](http://www.htmq.com/html5/canvas.shtml) …… 図形を描く

## 課題：サンプルプログラムを作ろう:Javascript-LV4
+ [お絵かきアプリを作る](http://wise9.jp/archives/1151)  
http://www.html5.jp/canvas/
+ [メモ帳アプリを作る](https://github.com/shogirin/acthouse_pg_shortclass/blob/master/practice_html5/memo/basic.html)
+ [メモ帳アプリを作る2](https://github.com/shogirin/acthouse_pg_shortclass/blob/master/practice_html5/memo/index.html)