# インストールおよび事前セットアップ

「ゆかり」の基本機能を動作させるためにソフトウェアのインストール方法を説明します。

インストール順番は
xampp
↓
ゆかり
↓
MPC-BE, Everything

となります。

## ダウンロード

次のリンク先から各ソフトウェアをダウンロードします。
* xampp https://www.apachefriends.org/jp/download.html  

リンク先のダウンロードページ

![xamppダウンロード](images/xampp_download.png "xamppダウンロード")

から、PHPバージョンが8.0以上のもの（それ以下だとトラック検出機能等で不具合が確認されています）をダウンロード  
 （**PHP7以下は動作検証されていません**）


* ゆかり https://github.com/bee7813993/KaraokeRequestorWeb/releases/latest

リンク先の最新リリースのページの下部にある「Assets」

![ゆかりダウンロード](images/yukari_download.png "ゆかりダウンロード")

から、インストーラー「KaraokeRequestorWebSetup-X.X.X.exe」をダウンロード


* MPC-BE

MPC-BEには2つの入手先があります。**キー変更（[キーチェンジ](keychange)）を使う場合は「Easy Key Changer 同梱版」がおすすめです。**（キーチェンジはほぼ全員が使用する機能です）

**A. Easy Key Changer 同梱版**  
https://github.com/bee7813993/MPC-BE/releases/tag/v1.9.1.14_ekc

「ゆかり」の開発者が MPC-BE 1.9.1 をベースにビルドしたもので、SHINTAさん作の **Easy Key Changer**（Ver 1.17C）を作者の許諾を得て同梱しています。
インストーラーのチェック1つでキー変更が使えるようになり、従来必要だった LAV Filters・ffdshow Audio Processor の追加導入が不要です。
MPC-BE 本体としての使い方・設定は、以降の説明のとおりで公式版と変わりません。

ページ下部の「Assets」から `MPC-BE.1.9.1.14.x64.exe`（インストーラー）をダウンロードします。**64bit版のみの提供です。**
（インストールせずに使うポータブル版 `MPC-BE.1.9.1.14.x64.7z` もあります → [キーチェンジ](keychange)）

**B. 公式版**  
https://sourceforge.net/projects/mpcbe/files/MPC-BE/Release%20builds/

リンク先のダウンロードページ

![MPC-BEダウンロード](images/MPCBE_download.png "MPC-BEダウンロード")

から最新版のある「一番上のバージョン番号」の中の  
インストーラー「MPC-BE.X.X.X.x64-installer.zip」
をダウンロードする。

基本的に 64bit版であるファイル名に「x64」がついているインストーラーを使用してください。  
パフォーマンスに問題があるので、バージョン1.8以上の物を使用してください

キー変更を使う場合は、別途「簡易キーチェンジャー」のセットアップが必要です → [キーチェンジ](keychange)

| | A. Easy Key Changer 同梱版 | B. 公式版 |
|---|---|---|
| キー変更 | インストーラーのチェック1つで使える | 別途「簡易キーチェンジャー」等のセットアップが必要 |
| バージョン | MPC-BE 1.9.1 ベース（表示は `1.9.1.14_ekc`） | 最新版が随時公開される |
| 対応 | 64bitのみ | 32bit / 64bit |
| その他 | 字幕ファイルの自動認識で使う区切り文字（`.` `\` `-` `_`）を従来どおりにしています | — |

> 💡 バージョン表示の `1.9.1.14_ekc` は同梱版独自のものです。公式サイトには同じ番号のものはありません。

* Everything https://www.voidtools.com/downloads/  
（[ゆかりすたー](search_listerdb)のデータベースで検索する場合は必須ではありませんが、インストールされていると便利です）

リンク先のダウンロードページ

![Everythingダウンロード](images/EverythingDownload.png "Everythingダウンロード")

から、使用するOSで動作するInstallerをダウンロード。


## インストール

### xampp

ダウンロードしたセットアッププログラムを実行します。  
セットアップ中の機能選択では、最低限ApacheとPHPにチェックが入っていれば問題ないです。(多くてもおそらく問題ない)

![xamppインストール](images/xampp_setup.png "xamppインストール")

xamppが標準の「c:\xampp」にインストールされているとして、以降のセットアップの説明をします。

### ゆかり

ダウンロードしたインストーラーを実行します。  
インストール先の指定では、先ほどxamppをインストールしたフォルダ以下のhtdocsフォルダを指定します。(xamppのインストール先を標準のインストール先から変えていない場合は最初から入っている値を使用できる)

![ゆかりインストール](images/yukari_setup.png "ゆかりインストール")


### MPC-BE

MPC-BEのセットアッププログラムを実行しインストール。  
「コンポーネントの選択」にて「**MPC Video Renderer**」を選択します。

Easy Key Changer 同梱版を使う場合は、あわせて「**Easy Key Changer 1.17 (SHINTA)**」にもチェックを入れてください。

![MPC-BE コンポーネントの選択](images/mpcbe_ekc_components.png "MPC-BE コンポーネントの選択")

> ⚠️ 「既定のインストール」では **Easy Key Changer にチェックが入っていません。** 手動でチェックを入れてください。
> （チェックを入れると、上の選択が自動的に「カスタム インストール」に変わります。それで問題ありません）
> チェックを入れ忘れても、後からインストーラーを実行し直して追加できます。

> 💡 チェックを入れただけでは、まだキー変更は使えません。MPC-BE 側で「外部フィルター」への登録と、「ゆかり」の設定が必要です。手順は → [キーチェンジ](keychange)

#### 設定
「再生」設定で、再生を1回に設定

![ゆかりインストール](images/MPC-BEconfig1.png "ゆかりインストール")

「プレーヤー」設定で  
「終了時のPnS拡大率を記憶」  
にチェックを入れる

![MPC-BE 設定 - プレーヤー](https://github.com/user-attachments/assets/c8a1ba71-8a0d-421d-85d9-89e79edc8793)

「ウィンドウサイズ」 設定で  
「終了時のウィンドウ位置を記憶する」  
「終了時のウィンドウサイズを記憶する」  
にチェックを入れる

![MPC-BE 設定 - ウィンドウサイズ](https://github.com/user-attachments/assets/3fed45e6-588a-4bd5-a219-9b37d7cedb45)

全画面表示設定で  
「全画面表示でファイルを開く」にチェックを入れる。  
「再生終了時に全画面表示を解除する」のチェックを外しておくと、再生終了後にフルスクリーンが解除されなくなります。（お好みで設定してください）

![MPC-BE 設定 - 全画面表示](https://github.com/user-attachments/assets/a53af2b5-bd02-4d5b-9cbb-fa14e5162790)



「ウェブ インタフェース」設定で「待機するポート：」にチェックを入れ、右の番号を「13579」とする。

![MPC-BE 設定 - ウェブ インタフェース](https://github.com/user-attachments/assets/f1cabd5f-34f3-44c8-a4ed-6d0ca452ee06)

「映像」の設定で「ビデオレンダラー」として「MPC Video Renderer」を選択。

![ゆかりインストール](images/MPC-BE_VideoRenderer.png "ゆかりインストール")


【再生が重く感じるPCの場合は】  

「MPC Video Renderer」を選択した状態で右の「プロパティ」ボタンを押す。

![image](https://github.com/user-attachments/assets/bfaa0249-7fbb-413f-8a22-917bd5640366)

「Use for resizing」をオフ、
「Chroma upsampling」「Upscaling」「Downscaling」は選択できる一番上の物を選択します。

![image](https://github.com/user-attachments/assets/ab8e47c0-32a6-452f-98e5-a0f461827d8f)


「音声」の設定で「音声レンダラー」として「MPC Audio Renderer」を選択。

![ゆかりインストール](images/MPC-BE_AudioRenderer.png "ゆかりインストール")


「OK」もしくは「適用」で設定を反映させると、  
Windows ファイアウォールの設定画面が出るので、両方のネットワークを通信許可するようにチェックを入れて「アクセスを許可する」ボタンを押す。

![ゆかりインストール](images/MPCFW.jpg "ゆかりインストール")

### Everything

ダウンロードしたインストーラーを実行します。  
インストールの際に特に気にするポイントはありません。

#### 設定

対象の動画ファイルだけが検索できるように設定する。
「検索データ」→「NTFS」の設定ですべてのドライブで「データベースに含める」のチェックを外す。(意図しない場所にあるファイルが検索されないようにするため)

![ゆかりインストール](images/Everything_Setting1.png "ゆかりインストール")

「検索データ」→「フォルダ」の設定に、動画が入っているディスク＆フォルダを追加する。  
後でディスクを追加したときは、ここに追加設定をする。  
「ゆかり」の設定の「ダウンロードフォルダ」に設定したフォルダもここに追加し、「時間間隔毎に更新」→「3分」程度に設定する

![ゆかりインストール](images/everythingpath.jpg "ゆかりインストール")

「検索データ」→「除外」設定の中の「検索対象を以下のファイルのみに制限する」の欄に、  
動画の拡張子を設定する。  
例）  
`*.mp4;*.avi;*.mkv;*.flv;*.mpg;*.mov;*.wmv,*.mp3;*.m4a;*.wav;*.wma`  
ほかのファイル形式とかあるならそれも追記する。  

![ゆかりインストール](images/Everything_Setting3.png "ゆかりインストール")

「HTTPサーバ」設定の中の  
「HTTPサーバを有効」にチェック  
「HTTPサーバポート」に「81」を指定  
「HTTPのダウンロードファイルを許可する」はチェックをするとプレビュー機能が一部使えるようになります(任意)  

![ゆかりインストール](images/everythin_http.jpg "ゆかりインストール")

「OK」もしくは「適用」で設定を反映させると、  
Windows ファイアウォールの設定画面が出るので、両方のネットワークを通信許可するようにチェックを入れて「アクセスを許可する」ボタンを押す。(Windows標準じゃないファイアウォールソフトが入っている場合は別のところで設定する必要がある。いかに出てくるファイアウォールの内容も同様)

![ゆかりインストール](images/everythingFW.jpg "ゆかりインストール")


### オンライン接続用のセットアップ

参加者を外部ネットワークから接続させたい場合、現在は **WireGuard Portal** 方式を使用します。セットアップ手順は → [オンライン接続](Online-Connection)

> 旧来の pfwd（`pfwd_forykr\setup.bat`）方式は、WireGuard Portal に一度登録すると使えなくなります。pfwd を使う特別な事情がある場合のみ、[オンライン接続 - 旧方式（pfwd）について](Online-Connection#旧方式pfwdについて)を参照してください。

### オンラインアップデート

全ての設定が終わった後、「ゆかり」の設定画面にある
「オンラインアップデート画面」ボタンから、
最新版にアップデートすることをお勧めします。

手順の詳細は → [オンラインアップデート](onlineupdate)

以下の画像のようなエラー画面が表示されることがありますが、アップデートは成功しているのでブラウザの戻るボタンなどから戻って通常に使用できます。  
次のオンラインアップデートからエラー画面の表示はなくなります。

![image](https://github.com/user-attachments/assets/21cbe549-07fd-4d83-9900-83ed17b5c18e)



# 合わせてセットアップするもの

以下は任意機能ですが、ほぼ全員が使用する機能なので合わせてセットアップしておくことをお勧めします。それぞれのページの手順を参照してください。

* **ゆかりすたー**（曲情報データベース作成アプリ）  
[Microsoft Store](https://apps.microsoft.com/store/detail/%E3%82%86%E3%81%8B%E3%82%8A%E3%81%99%E3%81%9F%E3%83%BC-4-nebula/9NPC1S45SNHB?hl=ja-jp&gl=jp) からインストールします。作成したデータベースを使った検索の設定は → [りすたーDB検索](search_listerdb)

* **キーチェンジ**（再生時にキー（音程）を変更できるようにする）  
Easy Key Changer 同梱版の MPC-BE を入れた場合は、MPC-BE の外部フィルター設定と「ゆかり」の設定だけで使えます。
公式版の MPC-BE を入れた場合は、SHINTAさん作の「簡易キーチェンジャー」を別途セットアップします → [キーチェンジ](keychange)

* **コメント表示**（コメントを再生画面に流せるようにする）  
SHINTAさん作の「ゆっこビュー」のセットアップと「ゆかり」の設定が必要です → [コメント表示機能](comment)

# mp3＋歌詞ファイル方式を使う場合（foobar2000の設定）

動画ファイルではなく、mp3等の音楽ファイル＋タイムタグ付き歌詞ファイルで再生する方式（[対応している再生形式](playableformat)参照）を使用したい場合のみ設定します。
foobar2000は「ゆかり」に同梱しているので設定のみになります。

本ツールを解凍したところ(c:\xampp\htdocs)にある「foobar2000」フォルダの中に「foobar2000.exe」という実行ファイルがあるのでダブルクリックで起動する。

![ゆかりインストール](images/foobar_location.png "ゆかりインストール")

初回起動の場合、Windows ファイアウォールの設定画面が出るので、両方のネットワークを通信許可するようにチェックを入れて「アクセスを許可する」ボタンを押す。(2回目以降は出ないはず)

![ゆかりインストール](images/foobarFW.jpg "ゆかりインストール")

起動画面

![ゆかりインストール](images/foobar_start.png "ゆかりインストール")

（実運用時はfoobar2000のウィンドウを表示したい画面で最大化しておく）

Library→Configureを選択して設定画面を出し、  
Lyrics Art→「歌詞１」の設定を表示  
「フォント」の設定で手持ちのフォントを設定する。  

![ゆかりインストール](images/foobar_font.png "ゆかりインストール")

Playback→Outputを選択して、  
Deviceが「DS：プライマリサウンドドライバー」になっていなければ「DS：プライマリサウンドドライバー」を選択  
（もしくは、再生したいサウンドデバイスを設定）

![ゆかりインストール](images/foobar_audiooutput.png "ゆかりインストール")

Lyrics Art→画像タブ→追加ボタンを押して  
Filename formatに「 $replace(%path%,%filename_ext%,)%filename%\* 」がなければ、「追加」ボタンを押して追加

![ゆかりインストール](images/foobar_addart1.png "ゆかりインストール")

特に背景が指定されていないオーディオファイルを再生する際に背景画像を表示したい場合  
画像があるフォルダをFilename formatに記入してOK

(例 C:\Users\Public\Pictures\ のフォルダを指定)

![ゆかりインストール](images/foobar_addart2.png "ゆかりインストール")

# 次のステップ

- インストールが終わったら → [当日準備](prepare)
- 参加者を外部ネットワークから接続させたい場合 → [オンライン接続](Online-Connection)
- 動作がおかしくなった場合の入れ直し → [アンインストールおよびクリーンインストール](クリーンインストール)




