<p align="center"><img src="images/icon.png" width="160" alt="NekoCursorのアイコン"></p>
<h1 align="center">NekoCursor</h1>
<p align="center">マウスカーソルが猫になる Mac アプリ</p>

<p align="center"><a href="https://github.com/yuuyuu86/NekoCursor/releases/latest/download/NekoCursor.dmg"><b>最新版をダウンロード（DMG）</b></a></p>

![設定画面](images/settings.png)

- 猫、トラ、キツネ、柴犬、パンダなど、45種類の動物から選べます。
- カーソルを追いかけて走り、クリックでパンチし、放っておくと眠ります。
- つかんで投げられる毛糸玉があります。
- 色、体型、大きさ、動きの速さを設定画面で変え、その場で試してから保存できます。

## 必要なもの

macOS 14 以降の Mac（Apple silicon / Intel）。Intel の Mac の実機では、まだ動作を確認していません。

## ダウンロードと始め方

1. [NekoCursor.dmg](https://github.com/yuuyuu86/NekoCursor/releases/latest/download/NekoCursor.dmg) をダウンロードして開きます。
2. NekoCursor を Applications フォルダへドラッグします。
3. 「アプリケーション」フォルダの NekoCursor を開きます。初回は警告が出るので、「完了」を押します。
4. 「システム設定」→「プライバシーとセキュリティ」を開き、下の方の「このまま開く」を押します。

> 警告が出るのは、Apple の有料の開発者登録による確認（公証）を受けていないためです。気になる場合は、[リリースのページ](https://github.com/yuuyuu86/NekoCursor/releases/latest)にある SHA-256 の値と、手元のファイルが一致するか確かめられます。
>
> ```bash
> shasum -a 256 ~/Downloads/NekoCursor.dmg
> ```

起動すると、カーソルが猫に変わり、メニューバーに猫のアイコンが出ます。設定、一時停止、終了はそこから行います。

## 新しい版が出たら

アプリが約12時間ごとに新しい版を確認し、見つかると通知します。初回に「通知を許可しますか」と聞かれたら、許可してください。許可しなくても、メニューバーの猫アイコンに「•」が付き、メニューに「新しい版を入手…」が出ます。

入れ替えは手動です。メニューから NekoCursor を終了し、新しい DMG から Applications フォルダへドラッグして「置き換える」を選びます。設定はそのまま残ります。

確認のときは GitHub に接続するだけで、設定や使い方の情報は送りません。メニューの「新しい版が出たら知らせる」で止められます。

## 操作

| 操作 | 猫の反応 |
|---|---|
| 左 / 右 / 中クリック | 左手 / 右手 / 両手でパンチ |
| ドラッグ | 両手でつかんで伸びる |
| スクロール | 転がる |
| やさしく往復させる | ゴロゴロ鳴く |
| 激しく振る | 目を回して倒れる |
| 放っておく | 座って、そのうち眠る |

実際にクリックされる位置は、猫の足先にあるオレンジの点です。

## 困ったとき

- **元のカーソルに戻したい**: メニューの「一時停止」か「NekoCursorを終了」を選びます。
- **毛糸玉が邪魔でクリックできない**: 玉をつかんで動かすか、メニューの「毛糸玉を出す」を切ります。
- **削除したい**: 終了してから、アプリをゴミ箱に入れます。
- **そのほかの不具合**: [Issues](https://github.com/yuuyuu86/NekoCursor/issues) で知らせてください。

カーソルを隠すために macOS の非公開の機能を使っているため、将来の macOS では動かなくなる可能性があります。

---

[catcursor.space](https://www.catcursor.space/) に着想を得て、コード・絵・音をすべて自作した非公式の別アプリです。Cat Cursor とは関係ありません。このリポジトリにはアプリ本体と説明だけを置いています。
