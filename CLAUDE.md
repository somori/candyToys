# CandyToys（食玩・ガチャ発売日カレンダー）

Claude Code 向けの概要メモです。**このリポジトリは公開されています。** このファイルにも、コミットにも、PR説明にも、URL・パスワード・トークン・管理用の操作手順など悪用につながる情報を書かないこと。
運用の詳しい仕様（Worker の操作方法など）は非公開の場所で管理しています。必要ならユーザーに聞いてください。

**ユーザーへの返信・コミットメッセージ・PR説明はすべて日本語で書くこと。**

## 構成

- `main` ブランチ直下を GitHub Pages でそのまま公開しています。ビルド工程・パッケージ管理・テストはありません。
- データは Firebase Realtime Database に置き、`index.html` が全件をリアルタイム購読して表示します。
- 商品の自動登録、画像・日付の取り直し、くじ更新チェック、Threads への自動投稿は Cloudflare Worker が担当しています。Worker のソースはこのリポジトリには入っていません。

| ファイル | 役割 |
|---|---|
| `index.html` | 本体。CSS・HTML・JS（`<script type="module">`）を1ファイルに持つ |
| `kuji-checker.html` | くじサイトの更新チェッカー（Worker の結果を表示） |
| `privacy.html` | プライバシーポリシー |
| `logo.png` | ロゴ・favicon・OGP画像 |

## 商品データ（`items`）

| フィールド | 内容 |
|---|---|
| `name` | 商品名 |
| `genre` | `shokugan` / `gacha` / `figure` / `ichiban` / `collection` / `prize` |
| `dateType` | `exact`（日付確定）/ `month`（月のみ）/ `period`（上旬・中旬・下旬・第n週）。未設定は `exact` |
| `date` / `dateMonth` / `datePeriodMonth` + `datePeriodSub` | `YYYY-MM-DD` / `YYYY-MM` / `YYYY-MM` + `early`・`mid`・`late`・`w1`〜`w5` |
| `price` / `note` / `img` / `url` | 価格・メモ・商品画像URL・公式商品ページURL |
| `autoImported` | 自動登録なら `true`。手動登録・CSV取込には無い |
| `updatedAt` | ミリ秒タイムスタンプ |

## index.html のメモ

- 表示はカード・リスト・カレンダーの3種類と、月タイムライン、ジャンル絞り込み。
- お気に入り（「ほしい！」）は `localStorage` に保存し、今日・明日発売ならブラウザ通知を出します。
- `onclick="..."` から呼ぶ関数は module スコープなので `window.xxx = ...` で公開しています。新しい関数も同じようにすること。

## 作業のルール

- `main` にマージするとすぐ公開されるので、変更は PR で出してユーザーに確認してもらうこと。
- 手動登録（`autoImported` なし）のデータを自動処理で消したり上書きしたりしない。
- 本番データを書き換える処理は、確認用の出力をユーザーに見せてから実行する。
- 外部サイトへの巡回件数や頻度を増やす変更は控えめにする。
- LINE 通知は削除済みなので、復活させない。
