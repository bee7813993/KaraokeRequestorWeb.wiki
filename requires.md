# 必要な機材・環境

## 必要なもの(機材)

* Windows PC (HDMI出力端子があるもの)
* 映像出力ケーブル (PCのHDMI出力から店のTV等の映像入力へ繋ぐもの)
* 音声接続ケーブル (PCの音声出力からアンプ等の入力へ繋ぐもの。接続パターンは[機器の接続](機器の接続)参照)
* パソコンをインターネットに接続する環境（スマホのテザリングで十分。USB接続でのテザリングが安定） または Wifiアクセスポイント

(あると安心なもの)
* ミキサー  
初めての店・部屋では音声まわりが分からないので持参がおすすめ。詳細は[機器の接続](機器の接続)

(カラオケ配信自動切り替えを使用する場合)
* HDMIセレクター (Blackmagic ATEM Mini。要HDMIスプリッター)  
HDMIの切り替えで動画再生とカラオケ配信を自動で切り替えるために使用。詳細は[カラオケ配信切替](shopkaraoke)

## PCのスペック

- 必要環境
    * TV出力(HDMI出力)ができて、TV出力画面で再生したい動画が問題なく再生できる性能のあるもの
    * メモリ 4GB 以上
    * ディスク空き容量 1GB以上
- 推奨環境（誰が作った動画でも安定して再生できる目安。CPUに他の処理の負荷がかかっていてもHEVC(H.265)の4K 60fps動画を再生できます）
    * CPU: Intel 第7世代以降の Core i3 以上、または内蔵GPU搭載の AMD Ryzen（2000シリーズ以降）。Celeron・Atom系は非推奨  
    （HEVC(H.265)の4K動画を内蔵GPUのハードウェアデコードで再生できる世代です。これより前の世代だとCPUでのデコードになり負荷が非常に高くなります）
    * HDMI出力が 4K 60fps (HDMI 2.0以上) に対応していること
    * メモリ 8GB 以上
    * ディスク空き容量 2GB以上。SSD必須（HDD、eMMCは非推奨）

## 必要なもの(ソフトウェア)

（[インストール](install)で改めて説明します）

- 本ソフトウェア「ゆかり」一式 https://github.com/bee7813993/KaraokeRequestorWeb/releases/latest
- XAMPP : Webサーバー・PHP実行環境 https://www.apachefriends.org/jp/index.html
- Everything Search Engine : ファイル検索ソフトとして http://www.voidtools.com/
- MediaPlayerClassic-BE : 動画再生ソフトとして http://sourceforge.net/projects/mpcbe/
    (MPC-HCだとyoutube直接再生とかが動作しなかった)
    キー変更を使う場合は、Easy Key Changer を同梱した配布版が簡単です（[インストール](install)で説明します）
- foobar2000 : 音楽Player（「ゆかり」に同梱。mp3＋タイムタグ付き歌詞ファイル方式を使う場合のみ設定） https://www.foobar2000.org/

## ネットワーク環境

参加者の端末を機材PCと同じネットワークに接続させる（ローカル接続）か、
インターネット経由で接続できるようにする「オンライン接続」が使用できます。

- オンライン接続の手順は → [オンライン接続](Online-Connection)
- ローカル接続の手順は → [ローカル接続（オフライン運用）](ローカル接続)
