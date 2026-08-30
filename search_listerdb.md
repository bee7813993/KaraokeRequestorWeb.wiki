# りすたーDB検索（ゆかりすたー連携）

**ゆかりすたー**が作成する曲情報データベース（りすたーDB）を使用して、
ファイル名だけでなく、**作品名・歌手名・曲名・シリーズ・カテゴリー**などのさまざまな方法で動画ファイルを検索できるようにする機能です。
機材PC内のデータベースを使うため、**インターネット接続は不要**です。

りすたーの最新版は「**ゆかりすたー 4 NEBULA**」で、現在の「ゆかり」はこれに対応しています。

## 準備

1. **ゆかりすたー 4 NEBULA** を [Microsoft Store](https://apps.microsoft.com/store/detail/%E3%82%86%E3%81%8B%E3%82%8A%E3%81%99%E3%81%9F%E3%83%BC-4-nebula/9NPC1S45SNHB?hl=ja-jp&gl=jp) からインストールします。（→ [インストール](install)の「合わせてセットアップするもの」）
2. ゆかりすたーで動画のあるフォルダーを対象にして、曲情報データベースを作成します。（ゆかりすたー側の使い方はゆかりすたーのヘルプを参照してください）
3. データベースファイル（List.sqlite3）の場所と、ゆかりの設定の「**りすたーDBファイルパス**」が一致していることを確認します。標準の `list\List.sqlite3` に出力していれば、設定はそのままで動作します。

![りすたーDBファイルパス](images/listerdb_dbpath.png "りすたーDBファイルパス")

> 💡 [設定画面](configure)の「各種操作ボタン」には「**ゆかりすたー起動**」ボタンがあり、ここからゆかりすたーを起動することもできます。

> 💡 ゆかりすたーがデータベースを生成している間は、検索画面に「**ゆかりすたーがDBを生成中です。現在はファイル名でのみ検索できます。**」と表示されます。生成が終わると、すべての検索方法が使えるようになります。

## 設定: 検索画面に表示する項目

[設定画面](configure)の「**検索画面に表示する項目**」で、検索画面に表示する検索方法と表示順を設定します。ドラッグで表示順を変更できます。

![検索画面に表示する項目](images/listerdb_searchitems.png "検索画面に表示する項目")

| 項目 | 内容 |
|---|---|
| キーワード詳細検索（りすたー） | 検索対象の項目を細かく指定できる詳細検索フォーム |
| 検索画面表示メッセージ | [トップ画面メッセージ](message)で設定した検索画面用メッセージ |
| キーワード検索（りすたー） | 「検索ワード（ふりがな・作品名・曲名・歌手名・ファイル名の一部）」の検索フォーム |
| りすたーDB検索 | 作品名インデックス検索と、ゆかりすたー一覧へのリンク |
| ファイル名検索（Everything） | Everythingを使った従来のファイル名検索 |
| 外部検索（anison.info / banditの隠れ家）（Everything） | 外部サイトを使った検索。設定「インターネット接続」が「使用しない」の場合は、チェックしていても表示されません |

## 設定: ゆかりすたー一覧へのリンクを表示する

ゆかりすたーが生成する曲一覧ページ（新着・カテゴリー別など）へのボタンを検索画面に表示するには、「**検索画面表示メッセージ**」を使います。

1. 「検索画面に表示する項目」で「**検索画面表示メッセージ**」を表示にします。
2. [設定画面](configure)の「トップ画面メッセージの設定」→「**検索画面表示メッセージ**」に、以下のHTMLを設定します。（`#yukarihost#` の部分はホスト名に自動で置き換わります）

```html
【ゆかりすたー 4 NEBULA 一覧】<br>
<div class="container px-2">
  <div class="row row-cols-2 row-cols-md-3 row-cols-lg-4 g-2">
    <div class="col">
      <a href="list/List_index_New.php?yukarihost=#yukarihost#" class="btn btn-secondary btn-sm w-100 py-1">新着</a>
    </div>
    <div class="col">
      <a href="list/index.php?yukarihost=#yukarihost#" class="btn btn-secondary btn-sm w-100 py-1">カテゴリー別</a>
    </div>
    <div class="col">
      <a href="list/List_index_Series.php?yukarihost=#yukarihost#" class="btn btn-secondary btn-sm w-100 py-1">シリーズ別</a>
    </div>
    <div class="col">
      <a href="list/List_index_Season.php?yukarihost=#yukarihost#" class="btn btn-secondary btn-sm w-100 py-1">期別</a>
    </div>
    <div class="col">
      <a href="list/List_index_Period.php?yukarihost=#yukarihost#" class="btn btn-secondary btn-sm w-100 py-1">年代別</a>
    </div>
    <div class="col">
      <a href="list/List_index_Artist.php?yukarihost=#yukarihost#" class="btn btn-secondary btn-sm w-100 py-1">歌手別</a>
    </div>
    <div class="col">
      <a href="list/List_index_Composer.php?yukarihost=#yukarihost#" class="btn btn-secondary btn-sm w-100 py-1">作曲者別</a>
    </div>
    <div class="col">
      <a href="list/List_index_Tag.php?yukarihost=#yukarihost#" class="btn btn-secondary btn-sm w-100 py-1">タグ別</a>
    </div>
  </div>
</div>
```

すると、検索画面の上部に【ゆかりすたー 4 NEBULA 一覧】のボタン群が表示されるようになります。

## 設定: カテゴリーの表示順・非表示（listerdb_config.ini）

「作品名インデックス検索」のカテゴリーの表示順と表示/非表示は、設定ファイル **`listerdb_config.ini`** で制御できます。

- 置き場所は「ゆかり」の**インストールフォルダ直下**（標準では `C:\xampp\htdocs\listerdb_config.ini`）です。
- **任意の設定ファイル**なので、無くてもエラーにはなりません。ファイルが無い場合は、DBから取得した順でそのまま表示されます。

設定例:

```ini
[category_order]
category_name[]=アニメ
category_name[]=ゲーム
category_name[]=ボカロ

[category_hidden]
category_name[]=特撮
category_name[]=その他
```

### [category_order]（並び順）

- `category_name[]=` に書いた順で、カテゴリーがページ上部から表示されます。
- iniに書いていないカテゴリーは削除されず、指定したカテゴリーの後ろに追加されます。
- 特殊名「**全部**」（全カテゴリー横断）と「**その他**」（カテゴリー未設定の作品）も指定できます。書けばその位置に、書かなければ自動的に最後尾に表示されます。
- DBに存在しないカテゴリー名を書いた場合は、単に無視されます。
- データが1件も無いカテゴリーは、そもそも画面に表示されません。

### [category_hidden]（非表示）

- `category_name[]=` に書いたカテゴリーは、インデックス検索に表示されなくなります。
- 「その他」「全部」も非表示指定できます。
- `[category_order]` と `[category_hidden]` の両方に同じ名前を書いた場合は、**非表示が優先**されます。
- セクション自体を書かなければ、従来通りの動作になります。

> 💡 このファイルは[設定バックアップ](configure#設定バックアップ)（backup_restore.php）の対象にも「りすたーDB設定」として含まれています。

## 検索画面での使い方

検索画面全体の使い方は → [検索](search)

![検索画面（ゆかりすたー一覧ボタン表示時）](images/listerdb_search_top.png "検索画面（ゆかりすたー一覧ボタン表示時）")

りすたーDBによって使えるようになるのは以下の検索方法です。

- **検索ワード** … ふりがな・作品名・曲名・歌手名・ファイル名の一部で検索できます。
- **作品名インデックス検索** … 「詳細検索（キーワード）」「作品名」「歌手名」「曲名」「シリーズ」「制作会社」のタブと、かなインデックスから辿れます。

![作品名インデックス検索](images/search_program_index.png "作品名インデックス検索")

- **【ゆかりすたー 4 NEBULA 一覧】**（上記の「検索画面表示メッセージ」を設定した場合） … ゆかりすたーが生成する曲一覧ページ（**新着・カテゴリー別・シリーズ別・期別・年代別・歌手別・作曲者別・タグ別**）に飛べます。一般／成人向けの区分にも対応しています。一覧から曲を選ぶとリクエスト確認画面へ進めます。

![ゆかりすたー 4 NEBULA 一覧（カテゴリー別）](images/listerdb_index_category.png "ゆかりすたー 4 NEBULA 一覧（カテゴリー別）")

## 製作者別設定（りすたーDB検索のみ有効）

[設定画面](configure)の「各種操作ボタン」に、りすたーDB検索と連動する製作者別の設定があります。

- **製作者優先表示設定** … 検索結果で特定の動画製作者の動画を優先的に表示します。
- **制作者別音ズレ・音量初期値設定** … 動画製作者ごとに、再生時の音ズレ補正・音量増減の初期値を設定します。
