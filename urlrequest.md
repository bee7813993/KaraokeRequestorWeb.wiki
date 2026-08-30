# URLリクエスト機能

リクエスト時に動画ファイルが置いてあるURLやYoutube等のURLを指定して再生することができる機能です。

> ※ ニコニコ動画のURL指定再生は現在使用できません。



## 準備

MPC-BEのURLを開く機能を使用するので、開きたいURLをMPC-BEで開いて
![MPC-BE-URLOPENTEST](images/mpcbe_youtubeopentest.png "MPC-BE-URLOPENTEST")

再生できることを確認してください。



### Youtube再生

もし、動作確認してみて、YouTubeが再生できない場合、MPC-BEがYouTubeのアップデートに追いついていない可能性があります。その場合以下の対応を行います。

MPC-BEの設定で

![MPC-BE-YOUTUBECONFIG](images/mpcbe_youtube_optionsetting.png "MPC-BE-YOUTUBECONFIG")

「動画共有サービス」の設定内の「youtube-dl」の項目にチェックを入れます。

※この項目がない場合は、MPC-BEのバージョンが古いので新しいものをインストールしてください。

https://github.com/ytdl-org/youtube-dl/releases

のサイトから

![DOWNLOAD-YOUTUBEDL](images/download_youtubedl.png "DOWNLOAD-YOUTUBEDL")

「youtube-dl.exe」をダウンロードし

MPC-BEのインストール先フォルダー

![SET-YOUTUBEDL](images/set_youtubedl.png "SET-YOUTUBEDL")

にyoutube-dl.exe ファイルを置きます。

これで、おそらくyoutubeのURLをMPC-BEで開くと再生できるようになります。

> ⚠️ **MPC-BEを入れ替えた場合は、置き直しが必要です。**
> [Easy Key Changer 同梱版](keychange)に入れ替えたときや、ポータブル版を使うようにしたときは、
> youtube-dl.exe を**新しいインストール先（ポータブル版なら展開先）に置き直して**ください。
> 置き忘れるとURL指定での再生ができなくなります。



※ もし過去に再生できていたのに再生できなくなった場合、youtubeの仕様が変わったと思われるので、改めて新しい「youtube-dl.exe」をダウンロードしてきて、MPC-BEのインストール先フォルダーにyoutube-dlを置きます。

※ この設定ができているMPC-BEでは、youtubeのURLを開いてから「ファイル」→ 「名前を付けて保存」でyoutubeの動画が保存できるので、怪しげな動画ダウンロードサイトを使うよりも便利になります。



## リクエスト方法

[いろいろ予約](variousrequest) の内容を参照ください




