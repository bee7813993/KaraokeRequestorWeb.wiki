![ゆかりフレンズ](wiki/images/yukarifriends_logo.png "ゆかりフレンズ")

ゆかり
===================

「ゆかり」【「ゆ」にばーさる(Universal) 「か」らおけ(Karaoke) 「り」くえすと(Request) うぇぶつーる(Web tool) 】は  
持ち込みカラオケを行う際に、カラオケ動画をブラウザ上でリクエストをするためツールです。

# 目的
持ち込みカラオケをする際に、参加者が手持ちのスマホ等でカラオケのデンモクのように曲を検索して予約できるようにする  
カラオケ以外でも参加者が曲選択できるイベントとかでも

# できること
## 持ち込み曲関連  
- 事前に登録作業など不要で、動画ファイルを入れたディスクを持ち寄って使用可能(ファイル名に少なくとも曲名が付いていること)
- 動画ファイルだけでなくmp3+タイムタグ付き歌詞ファイルも使用可能
- 参加者の手持ちの端末内の動画ファイルをアップロードして曲リクエスト可能 ※3
- ニコニコ動画の動画IDを指定して曲リクエスト可能 ※1  
- youtubeのURLを指定して曲リクエスト可能 ※1  

## 曲リクエスト関連  
- 参加者が手持ちの端末のブラウザから動画を検索しリクエストとして予約
- アニソンに関しては、作品名、歌手名(その他製作者も)、ブランド名から検索可能(anison.infoのサイトの情報を使用) ※1  
- 参加者がカラオケ配信曲を歌いたい場合は、「配信曲を歌う」とリクエストしておくと自分の番になるとカラオケ配信の画面＆音声に自動切替
- 曲リクエストされた曲は同じ人が連続しないよう自動で順番を並べ替え
- リクエスト再生順は参加者が手動で順番の入れ替え可能  

## 再生関連
- 曲リクエストされた曲を順番に自動再生
- 参加者が手持ちの端末から、再生中のPlayerの音量調節、再生停止再開、音声トラック変更(OnVocal/OffVocal等)、キー(音の高さ)変更等の操作可能
- 参加者が手持ちの端末から、ニコ生風にコメントを画面に流すことが可能   
- 字幕付きのカラオケ動画の代わりに、カラオケ配信の背景に好きな動画を流すことが可能 ※2

## その他
- 機材係は動作中は一切持ち込み用PCを操作する必要なし

※1 の機能はインターネット接続環境が必要  
※2 JoySound Maxを使用するか、HDMIスイッチャーV-1HD を使用して、カラオケ機はLive DAM or JoySound Max or f1 で可能
※3 オンライン接続では現在使用不可（通信速度の問題で）

# 必要な環境
## 機材
- Windows PC  
    - 必要環境
        * TV出力(HDMI出力)ができて、TV出力画面で再生したい動画が問題なく再生できる性能のあるもの
        * メモリ 4G 以上
        * ディスク空き容量 1GB以上
    - 推奨環境
        * TV出力(HDMI出力)ができて、TV出力画面でHEVC(H265)フルHD動画など誰が作った動画でも問題なく非フルスクリーンで再生できる性能のあるもの
        * CPU 第6世代 Intel Core m3、Intel Core i3 以上、CeleronはUシリーズならOKでNシリーズは非推奨。Atom CPUは非推奨
        * メモリ 4G 以上
        * ディスク空き容量 2GB以上。SSD推奨で、HDD、eMMCは非推奨

- 機材PCが安定してインターネット接続できる環境 または Wifiアクセスポイント

以上が最低限必要となるもの  
その他あると便利なもの
- USBビデオキャプチャ
カラオケ機の裏のHDMIが480pでしか認識しなかったり、そもそも接続口がなかったりする場合に動画再生とカラオケ配信を自動で切り替えるために使用  
- HDMIスイッチャー「V-1HD」  
カラオケ配信の歌詞の背景に好きな動画を流す機能のために使用。但し高価。

## ダウンロード
こちらからどうぞ [https://github.com/bee7813993/KaraokeRequestorWeb/releases](https://github.com/bee7813993/KaraokeRequestorWeb/releases)

## 使用するソフトウェア
- ファイル検索ソフト [Everything File Search](http://www.voidtools.com/,"everything")
- Web Server [xampp](https://www.apachefriends.org/jp/index.html)
- PHP実行環境 ( xamppに同梱 )
- 動画Player [MediaPlayerClassic BE](http://sourceforge.net/projects/mpcbe/)
- 音楽Player [foobar2000](https://www.foobar2000.org/) with foo_httpcontrol [plugin](https://bitbucket.org/oblikoamorale/foo_httpcontrol/wiki/Home)

# 使用方法（機材係編）

## 目次

- [TOP](Home)
- [必要なもの](requires)
- [再生可能形式](playableformat)
- [インストール](install)
- [当日準備](prepare)
- 画面説明
    - [予約一覧](requestlist)
    - [検索](search)
    - [いろいろ予約](variousrequest)
    - [リクエスト確認](requestconfirm)
    - [Player](Player)
    - [コメント](comment)
    - [接続情報表示](connectinfo)
    - [設定](configure)
- 各機能
    - [カラオケ配信切替](shopkaraoke)
    - [小休止](pause)
    - [オンラインアップデート](onlineupdate)
    - [再生モード](playmode)
    - [コメント表示](comment)
    - [トップ画面メッセージ](message)
    - [りすたーDB検索](search_listerdb)
    - [予約用曲リスト作成](otherlist)
    - [簡易認証](easyauth)
    - [セットリスト機能](playedlist)
    - [キーチェンジ](keychange)
    - [別プレーヤー再生](otherplayer)
    - [別部屋URL](otherroom)
    - [ヘルプURL指定](helpurl)
    - [リクエスト時ピッタリ移動](moveorder)
    - [表示優先度](prioritylist)
    - [見つからなかった曲リスト](notfoundlist)
    - [ビンゴ](bingo)
- [よくある質問](faq)

## 旧機材係向けマニュアル
[xampp版 カラオケ動画検索＆予約ツールの使い方（機材係編）](http://www.evernote.com/l/ANUl7riuX5JLUavqNoyb7QGPEjNmtZhUCSs/)


# 使用方法(参加者編) の例

* [カラオケ動画検索＆予約ツールの使い方（参加者編）(自動再生開始モード)](http://www.evernote.com/l/ANXA6HGFMU9EbawS_RPyX2y5ePA2UswU4q4/)
* [カラオケ動画検索＆予約ツールの使い方（参加者編）(手動再生開始モード)](http://www.evernote.com/l/ANXPm-79qtdJh6sWw_9dSBYQkowdldKZ_Ew/)
