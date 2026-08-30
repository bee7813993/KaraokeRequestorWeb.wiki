# 当日準備

ここでは、カラオケオフ開催することを前提に、当日の設定について説明します

## 機器の接続

機材PCと会場のTV・カラオケ機の接続を行います。接続パターンの詳細は → [機器の接続](機器の接続)

## 各ソフトウェアの起動

### xampp

スタートメニューからxamppコントロールパネルを起動。

![xamppCP](images/xampp_cp_stoptoStart.jpg "xamppCP")

コントロールパネル上のapacheの項目の「Start」ボタンを押す。
するとApacheが緑色の背景のStart状態になる。

![xamppCP](images/xampp_started.jpg "xamppCP")

PC起動時自動的にxamppを起動するようにするには、

まずxamppコントロールパネルの「Config」ボタン内の設定で
「Autostart of modules」の「Apache」にチェックを入れる。

「%AppData%\Microsoft\Windows\Start Menu\Programs\Startup」
をエクスプローラーで開き

C:\xampp\xampp-control.exe

のショートカットを「Startup」フォルダに作成する。

![xamppCP](images/xampp_startup.png "xamppCP")

### Everything

Everythingの「検索データ」→「フォルダ」の設定に、動画が入っているディスク＆フォルダを追加する。
途中でディスクを追加したときは、ここに追加設定をする。

![EverythingPath](images/everythingpath.jpg "EverythingPath")

### foobar2000（mp3＋歌詞ファイル方式を使う場合のみ）

"C:\xampp\htdocs\foobar2000\"の中の「foobar2000.exe」
をダブルクリックで起動、表示したい画面でタイトルバーをダブルクリックするなどして最大化しておいてください。

### 音量調整

MPCで何かテスト用動画を流します。  
MPCの音量が50%の状態でちょうどいい音量に聞こえるようにPCのメインボリュームを調整します。  
PCのメインボリュームを最大にしても音量が不足する場合は、  
（音声をアンプに接続している場合）アンプ側の音量を上げます。  
（カラオケ機のHDMI入力・音声入力に接続している場合）カラオケ機の外部入力に対応する音量を上げます(BGM音量等)  
（foobar2000を使用する場合）foobar2000の音量もMPCの50%と同じくらいになるように音量を調整しておきます。

## ゆかりの設定

http://localhost/  
にアクセスしゆかりのTOP画面を表示する。

「Help等」メニューの中の「設定」を押し

![yukari](images/yukari_enterconfig.png)

設定画面に入る。  
設定画面に認証が必要になっているので  
ユーザー名に「admin」と入力することでログインする。(パスワードは空白でOK)

### DBファイル名と動作モード

「DBファイル名」にその日用の新しいファイル名を指定します。「**日付ファイル名を生成**」ボタンを押すと「request_YYYYMMDD.db」形式のファイル名が自動で入ります。

「動作モード選択」をその日の使い方に合わせて設定します。（各モードの説明は → [再生モード](playmode)）

![yukari](images/yukari_config_daily1.png)

### 簡易認証（使用する場合）

「簡易認証」を「使用する」にして「簡易認証キーワード」を設定します。「キーワードランダム生成」ボタンも使えます。（詳細 → [簡易認証](easyauth)）

![yukari](images/yukari_config_daily2_easyauth.png)

### 別部屋URL（複数部屋開催の場合）

別部屋のURL(簡易認証の場合はキーワードを含んだURL)を確認して「別部屋URL設定」に設定します。
（別部屋設定はスタート後に別部屋のURLを確認してから追加設定してもいい。詳細 → [別部屋URL](otherroom)）

![yukari](images/yukari_config_daily3_otherroom.png)

### 設定の反映

以上の設定ができたら上部メニューの「**設定反映**」という緑のボタンか、設定画面の下の方にある「設定」ボタンを押して設定を反映します。

### オンライン接続の場合

[オンライン接続](Online-Connection)のセットアップが済んでいる前提で、

1. WireGuard for Windows でトンネルが**有効**になっていることを確認する（PC再起動後は再度有効化が必要。自動接続の設定は[オンライン接続](Online-Connection#pc-を再起動したときは)参照）
2. 設定画面の「**オンライン接続設定ページへ**」から接続ステータスを確認し、「オンライン接続: **OK**」「WireGuard: **実行中**」になっていることを確認する

![yukari](images/yukari_online_settings_top.png)

## 参加者への接続情報の共有

「Help等」メニューの中の「**接続情報表示**」をクリックして接続情報を表示し、参加者にそちらにアクセスしてもらう。（詳細 → [接続情報表示](connectinfo)）

参加者はブラウザからでも、スマホアプリ「[ゆかナビ](ゆかナビ)」からでも、この同じQRコードで接続できます。

![yukari](images/yukari_connectinfo.png)

## 自動再生の開始

リクエストがいくつか入って、「これから始めます」という時に、
「自動起動プログラム制御」ページを開いて「**Start**」ボタンを押す。

「自動起動プログラム制御」ページへは以下から入れます。

- **Player画面の下部**にある「自動実行開始、停止ページへ」（機材PC（localhost）で接続している場合や管理者ログイン済みの場合に表示）
- 設定画面内の「自動実行開始、停止ページへ」ボタン

![yukari](images/autoplayctrl.png)

これで準備完了です。イベント中の操作は → [当日の運用（イベント中〜終了）](当日の運用)
