###  1.概要<br/>
　ある語句を入力して検索すると、一緒につぶやかれているワードを集計して結果を表示する。<br/><br/>

### 2.アプリケーションのページ<br/>
　[Twitter関連語句検索](https://toaruit-1302.appspot.com/twittersearch)<br/><br/>
### 3.前提事項等<br/>
　・Javaおよびjquery(2.2.3)で実装しています。<br/>
　・使用しているライブラリはkuromoji-0.7.7とtiwitter4j-4.0.4です。<br/><br/>
### 4.ソースの構成<br/>
　【HTML(Jsp)】<br/>
　　・/war/twitter.jsp：トップのJsp<br/>
　【Java】<br/>
　　・/src/com/twitter/search配下：サーブレット・Util・Bean等のJava一式