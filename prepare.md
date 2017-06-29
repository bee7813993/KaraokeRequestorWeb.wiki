# 当日準備

ここでは、カラオケオフ開催することを前提に、当日の設定について説明します

##  機器の接続



# 各ソフトウェアの起動
## xampp 
スタートメニューからxamppコントロールパネルを起動。

![xamppCP](../wiki/images/xampp_cp_stoptoStart.jpg "xamppCP")

コントロールパネル上のapacheの項目の「Start」ボタンを押す。
するとApacheが緑色の背景のStart状態になる。

![xamppCP](../wiki/images/xampp_started.jpg "xamppCP")

PC起動時自動的にxamppを起動するようにするには、

まずxamppコントロールパネルの「Config」ボタン内の設定で
「Autostart of modules」の「Apache」にチェックを入れる。

「%AppData%\Microsoft\Windows\Start Menu\Programs\Startup」
をエクスプローラーで開き

C:\xampp\xampp-control.exe

のショートカットを「Startup」フォルダに作成する。

![xamppCP](../wiki/images/xampp_startup.png "xamppCP")

## Everything

Everythingの「検索データ」→「フォルダ」の設定に、動画が入っているディスク＆フォルダを追加する。
途中でディスクを追加したときは、ここに追加設定をする。

![EverythingPath](../wiki/images/everythingpath.jpg "EverythingPath")


## foobar2000
"C:\xampp\htdocs\foobar2000\"の中の「foobar2000.exe」
をダブルクリックで起動、表示したい画面でタイトルバーをダブルクリックするなどして最大化しておいてください。

## 音量調整
MPCで何かテスト用動画を流します。  
MPCの音量が50%の状態でちょうどいい音量に聞こえるようにPCのメインボリュームを調整します。  
PCのメインボリュームを最大にしても音量が不足する場合は、  
（HDMIをTV直結して、TVのイヤホン端子経由でアンプなどに接続している場合）TVの音量を上げます。  
（カラオケ機の外部入力端子に接続している場合）カラオケ機の外部入力に対応する音量を上げます(BGM音量等)  
foobar2000の音量もMPCの50%と同じくらいになるように音量を調整しておきます。  

## ゆかりの設定

http://localhost/  
にアクセスしゆかりのTOP画面を表示する。  

Help等のメニューの中の「設定」ボタンを押し  

![yukari](../wiki/images/yukari_enterconfig.png)

設定画面に入る。  
設定画面に認証が必要になっているので  
ユーザー名に「admin」と入力することでログインする。(パスワードは空白でOK)

DBファイル名にその日用の新しいファイル名を指定  
動作モードをその日の使い方に合わせて設定  

![yukari](../wiki/images/yukari_config_daily1.png)


簡易認証を使用する場合は「簡易認証キーワード」を設定し有効化

![yukari](../wiki/images/yukari_config_daily2_easyauth.png)

複数部屋開催の場合別部屋のURL(簡易認証の場合はキーワードを含んだURL)を確認して「別部屋URL設定」に設定
（別部屋設定はスタート後に別部屋のURLを確認してから追加設定してもいい）

![yukari](../wiki/images/yukari_config_daily3_otherroom.png)

以上の設定ができたら上部メニューの「設定反映」という緑のボタンか、設定画面の下の方にある「設定」ボタンを押して設定を行う

オンライン接続の場合は  
「pfwdプログラム起動停止」の「起動」ボタンを押す  
オンライン接続用ホスト名の設定の「更新」ボタンを押す。  
オンライン接続用ホスト名の設定のオンライン版接続確認の表示が「OK」になっていることを確認する。  

![yukari](../wiki/images/yukari_config_daily4_online.png)

「Help等」メニューの中の「接続情報表示」ボタンをクリックして  
接続情報を表示し、参加者にそちらにアクセスしてもらう。  

![yukari](../wiki/images/yukari_config_daily5_connectinfo.png)

リクエストがいくつか入って、  
「これから始めます」という時に  
設定画面内の「自動実行開始、停止ページへ」ボタンを押し、  

![yukari](../wiki/images/yukari_config_daily1.png)

自動再生ページに移動し、「Start」ボタンを押す。  

![yukari](../wiki/images/autoplay_exec.jpg)
