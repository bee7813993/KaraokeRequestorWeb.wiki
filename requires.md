# 必要な機材・環境

## 必要なもの(機材)

* Windows PC (HDMIか何かの映像出力端子があるもの)
* 映像出力ケーブル (PCの映像出力から店のTV等の映像入力へ繋ぐもの。場合によってはコンポジット=>HDMI変換 or HDMI=>コンポジット 変換が必要)
* パソコンをインターネットに接続する環境（USBで接続したスマホで、テザリングで十分） または Wifiアクセスポイント

(カラオケ配信自動切り替えを使用する場合)
* ビデオキャプチャデバイス(IOデータ GV-USB2 では動作確認できている)
カラオケ機の裏のHDMIが480pでしか認識しなかったり、そもそも接続口がなかったりする場合に動画再生とカラオケ配信を自動で切り替えるために使用
* もしくはHDMIスイッチャー「V-1HD」
カラオケ配信の歌詞の背景に好きな動画を流す機能のために使用。但し高価。

## PCのスペック

- 必要環境
    * TV出力(HDMI出力)ができて、TV出力画面で再生したい動画が問題なく再生できる性能のあるもの
    * メモリ 4G 以上
    * ディスク空き容量 1GB以上
- 推奨環境
    * TV出力(HDMI出力)ができて、TV出力画面でHEVC(H265)フルHD動画など誰が作った動画でも問題なく非フルスクリーンで再生できる性能のあるもの
    * CPU 第6世代 Intel Core m3、Intel Core i3 以上、CeleronはUシリーズならOKでNシリーズは非推奨。Atom CPUは非推奨
    * メモリ 4G 以上
    * ディスク空き容量 2GB以上。SSD推奨で、HDD、eMMCは非推奨

## 必要なもの(ソフトウェア)

（[インストール](install)で改めて説明します）

- 本ソフトウェア「ゆかり」一式 https://github.com/bee7813993/KaraokeRequestorWeb/releases
- XAMPP : Webサーバー・PHP実行環境 https://www.apachefriends.org/jp/index.html
- Everything Search Engine : ファイル検索ソフトとして http://www.voidtools.com/
- MediaPlayerClassic-BE : 動画再生ソフトとして http://sourceforge.net/projects/mpcbe/
    (MPC-HCだとyoutube直接再生とかが動作しなかった)
- foobar2000 : 音楽Player（「ゆかり」に同梱） https://www.foobar2000.org/

## ネットワーク環境

参加者の端末を機材PCと同じネットワークに接続させる（ローカル接続）か、
インターネット経由で接続できるようにする「オンライン接続」が使用できます。

オンライン接続の手順は → [オンライン接続](Online-Connection)
