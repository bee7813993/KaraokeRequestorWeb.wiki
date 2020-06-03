# URLリクエスト機能

リクエスト時に動画ファイルが置いてあるURLやYoutubeやニコニコ動画のURLを指定して再生することができる機能です。



## 準備

MPC-BEのURLを開く機能を使用するので、開きたいURLをMPC-BEで開いて
![MPC-BE-URLOPENTEST](../wiki/images/mpcbe_youtubeopentest.png "MPC-BE-URLOPENTEST")

再生できることを確認してください。



### Youtube＆ニコニコ動画再生

もし、動作確認してみて、YouTubeが再生できない場合、MPC-BEがYouTubeのアップデートに追いついていない可能性があります。その場合以下の対応を行います。

MPC-BEの設定で

![MPC-BE-YOUTUBECONFIG](../wiki/images/mpcbe_youtube_optionsetting.png "MPC-BE-YOUTUBECONFIG")

「動画共有サービス」の設定内の「youtube-dl」の項目にチェックを入れます。

※この項目がない場合は、MPC-BEのバージョンが古いので新しいものをインストールしてください。

https://github.com/ytdl-org/youtube-dl/releases

のサイトから

![DOWNLOAD-YOUTUBEDL](../wiki/images/download_youtubedl.png "DOWNLOAD-YOUTUBEDL")

「youtube-dl.exe」をダウンロードし

MPC-BEのインストール先フォルダー

![SET-YOUTUBEDL](../wiki/images/set_youtubedl.png "SET-YOUTUBEDL")

にyoutube-dl.exe ファイルを置きます。

これで、おそらくyoutubeのURLをMPC-BEで開くと再生できるようになります。



※ もし過去に再生できていたのに再生できなくなった場合、youtubeの仕様が変わったと思われるので、改めて新しい「youtube-dl.exe」をダウンロードしてきて、MPC-BEのインストール先フォルダーにyoutube-dlを置きます。

※ この設定ができているMPC-BEでは、youtubeのURLを開いてから「ファイル」→ 「名前を付けて保存」でyoutubeの動画が保存できるので、怪しげな動画ダウンロードサイトを使うよりも便利になります。



## リクエスト方法

[いろいろ予約](variousrequest) の内容を参照ください




