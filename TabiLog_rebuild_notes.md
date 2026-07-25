# TabiLog 再現メモ

作成日: 2026-07-25

## 目的

TabiLogは、旅行のしおり、予約情報、費用メモをひとつにまとめる個人用の旅行台帳アプリ。

AIに旅行予約メールやPDFを渡してTabiLog用JSONを作成し、TabiLogへ取り込む。旅行中の細かい支出はアプリ内で手入力する。

## 現在の主要機能

- 旅行一覧
- 新しい旅行の作成
- JSONから新しい旅行を追加
- JSONを今の旅行に追加
- JSONで今の旅行を置き換え
- しおり表示
- 費用集計
- 予約一覧
- 支出の手入力
- 予定・支出の削除
- 予定の手入力追加
- 今の旅行JSONをコピー
- CSVエクスポート
- JSON保存
- 共有HTML保存
- 印刷/PDF用表示
- AI用プロンプトの保管とコピー

## 主要ファイル

- `TabiLog.html`
  - アプリ本体。単体HTMLとして動作する。
- `index.html`
  - GitHub PagesのトップURLから`TabiLog.html`へ開くための入口。
- `manifest.webmanifest`
  - PWA用manifest。
- `service-worker.js`
  - 公開URLで開いたときの簡易オフラインキャッシュ。
- `assets/apple-touch-icon.png`
  - iPhoneホーム画面用アイコン。
- `assets/icon-192.png`
  - PWA用アイコン。
- `assets/icon-512.png`
  - PWA用アイコン。
- `assets/favicon-16.png`
  - ブラウザ用favicon。
- `assets/favicon-32.png`
  - ブラウザ用favicon。
- `assets/TabiLog.ico`
  - Windowsショートカット用アイコン。
- `TabiLog_spec.md`
  - 仕様メモ。
- `TabiLog_rebuild_notes.md`
  - この再現メモ。

## サンプル・旅行JSON

- `ishigaki_travel_ledger_v1_sample.json`
  - 石垣島旅行サンプル。
- `kumejima_travel_ledger_v1_from_pdfs.json`
  - 久米島旅行の静岡-那覇 / 那覇-静岡航空券。
- `kumejima_flights_naha_kumejima_202609.json`
  - 那覇-久米島往復航空券。
- `kumejima_diving_estivant_202609.json`
  - DIVE ESTIVANTのダイビング予約。
- `kumejima_hotel_20260918_20260924.json`
  - EN RESORT Kumejima EEF Beach Hotel宿泊予約。

## AIから旅行データを作る運用

1. TabiLogの `取込` タブを開く。
2. `AI用プロンプト` をコピーする。
3. Codex / Claude / ChatGPTに、予約メールやPDF内容と一緒に貼る。
4. AIにGoogle Calendar登録用予定とTabiLog用JSONを作ってもらう。
5. TabiLog用JSONだけをコピーする。
6. TabiLogの `AI生成JSONを貼り付け` に貼る。
7. 用途に合わせてボタンを選ぶ。

ボタンの使い分け:

- `今の旅行に追加`
  - 宿泊、追加航空券、アクティビティなどを既存旅行へ足す。
- `新しい旅行として追加`
  - まったく別の旅行として追加する。
- `今の旅行を置き換え`
  - AIで作り直した完全版JSONに差し替える。

## PCとスマホの手動同期

TabiLogの旅行データはブラウザのlocalStorageに保存されるため、PCとスマホでは自動同期されない。

PCからスマホへ旅行データを移す手順:

1. PCのTabiLogで対象旅行を開く。
2. `旅行` タブを開く。
3. `旅行JSONをコピー` を押す。
4. コピーしたJSONをメール、メモ、LINE、Google Drive、OneDriveなどでスマホへ送る。
5. スマホのTabiLogを開く。
6. `取込` タブへJSONを貼る。
7. `新しい旅行として追加` または `今の旅行を置き換え` を押す。

## GitHub Pagesで公開URL化する手順

1. GitHubでTabiLog用リポジトリを作る。
2. `outputs` 内の以下をリポジトリにアップロードする。
   - `TabiLog.html`
   - `index.html`
   - `manifest.webmanifest`
   - `service-worker.js`
   - `assets` フォルダ
3. GitHubのリポジトリ画面で `Settings` を開く。
4. 左メニューの `Pages` を開く。
5. `Build and deployment` の `Source` を `Deploy from a branch` にする。
6. Branchを `main`、フォルダを `/root` にして保存する。
7. 数分待って公開URLを開く。

公開URL例:

```text
https://ユーザー名.github.io/リポジトリ名/TabiLog.html
```

## iPhoneホーム画面に追加

1. iPhoneのSafariで公開URLを開く。
2. 共有ボタンを押す。
3. `ホーム画面に追加` を選ぶ。
4. 名前を `TabiLog` にする。
5. 追加する。

注意:

- ローカルHTMLより、GitHub Pagesなどの公開URLの方が安定する。
- PWAアイコンは `assets/apple-touch-icon.png` が使われる。

## Windowsデスクトップアイコン

ローカルHTMLを使う場合:

1. `TabiLog.html` を右クリックする。
2. `その他のオプションを確認` -> `送る` -> `デスクトップ（ショートカットを作成）`。
3. デスクトップのショートカットを右クリックして `プロパティ`。
4. `アイコンの変更` で `assets/TabiLog.ico` を指定する。

GitHub Pages公開後にURLショートカットを使う場合:

1. デスクトップを右クリック。
2. `新規作成` -> `ショートカット`。
3. 公開URLを入力する。
4. 名前を `TabiLog` にする。
5. 作成後、ショートカットの `アイコンの変更` で `assets/TabiLog.ico` を指定する。

## アイコン方針

- 石垣ブルー系のグラデーション。
- 白い飛行機マーク。
- 小さな `T` バッジ。
- iPhone、PWA、Windowsショートカットで使えるサイズを作成済み。

## 注意点

- TabiLogの旅行データはブラウザのlocalStorageに保存される。
- ブラウザや端末を変えるとデータは自動同期されない。
- 旅行データを残すには、定期的に `JSON保存` でバックアップする。
- 共有HTMLは見せる用、JSONは復元・編集用。
