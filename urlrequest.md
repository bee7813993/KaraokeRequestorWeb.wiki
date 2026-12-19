# URLリクエスト機能

リクエスト時に動画ファイルが置いてあるURLやYouTube等のURLを指定して再生することができる機能です。

> ※ ニコニコ動画のURL指定再生は現在使用できません。



## 準備

URLリクエストで予約された動画は、MPC-BEの「URLを開く」機能で再生します。

- **動画ファイルを直接指すURL**（`.mp4` などで終わるURL）は、そのままMPC-BEで開けます。
- **YouTubeなど動画共有サービスのURL**を開くには、MPC-BEに「yt-dlp」という外部ツールを設定する必要があります。
  MPC-BE 1.9.0 以降は内蔵のYouTube解析機能が使われなくなったため、この設定をしないとYouTubeは再生できません。

### 1. yt-dlp を設定する

#### MPC-BEの設定

MPC-BEの「表示」→「オプション」を開き、

![MPC-BE-YTDLPCONFIG](images/mpcbe_ytdlp_optionsetting.png "MPC-BE-YTDLPCONFIG")

「動画共有サービス」の設定内の「yt-dlp」の項目にチェックを入れます。
「実行可能ファイル」は `yt-dlp.exe` のままにします。

※ この項目が「youtube-dl」になっている場合や項目がない場合は、MPC-BEのバージョンが古いので新しいものをインストールしてください。

#### yt-dlp.exe のダウンロード

https://github.com/yt-dlp/yt-dlp/releases/latest

のサイトの「Assets」から

![DOWNLOAD-YTDLP](images/download_ytdlp.png "DOWNLOAD-YTDLP")

「yt-dlp.exe」をダウンロードします。

以下のリンクから最新版を直接ダウンロードすることもできます。

https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp.exe

#### yt-dlp.exe を置く

ダウンロードした yt-dlp.exe を、MPC-BEのインストール先フォルダー（標準では `C:\Program Files\MPC-BE`）の、`mpc-be64.exe` と同じ場所に置きます。

![SET-YTDLP](images/set_ytdlp.png "SET-YTDLP")

### 2. 再生できるか確認する

MPC-BEの「ファイル」メニューから「開く」画面を出し、「開く」欄にYouTubeなど予約に使いたいURLを入力して「OK」を押します。

![MPC-BE-URLOPENTEST](images/mpcbe_urlopentest.png "MPC-BE-URLOPENTEST")

再生できることを確認してください。

※ この設定ができているMPC-BEでは、YouTubeのURLを開いてから「ファイル」→ 「名前を付けて保存」でYouTubeの動画が保存できます。

### 再生できないとき

- **はじめから再生できない場合**は、「yt-dlp」にチェックが入っているか、yt-dlp.exe が `mpc-be64.exe` と同じフォルダーにあるかを確認してください。
- **以前は再生できていたのに再生できなくなった場合**は、YouTubeの仕様が変わったと思われます。
  改めて新しい「yt-dlp.exe」をダウンロードして、MPC-BEのインストール先フォルダーの yt-dlp.exe を上書きしてください。
  yt-dlp は更新の頻度が高いので、カラオケ会の前に最新版へ入れ替えておくと安心です。
- **以前の手順で「youtube-dl.exe」を置いていた場合**も、yt-dlp.exe に入れ替えてください。youtube-dl は更新が止まっており、現在のYouTubeは再生できません。

> ⚠️ **MPC-BEを入れ替えた場合は、置き直しが必要です。**
> [Easy Key Changer 同梱版](keychange)に入れ替えたときや、ポータブル版を使うようにしたときは、
> yt-dlp.exe を**新しいインストール先（ポータブル版なら展開先）に置き直して**ください。
> 置き忘れるとURL指定での再生ができなくなります。



## リクエスト方法

[いろいろ予約](variousrequest) の内容を参照ください




