# ai-team-dashboard

AIチーム（`Kei-bg/ai-team`）の状態を1画面で見る、読み取り専用のダッシュボードです。GitHub Pages で配信します。

- 公開URL: https://kei-bg.github.io/ai-team-dashboard/
- このリポジトリにあるのは画面（`index.html`）だけです。Issue などのデータは含みません
- データは、ブラウザから GitHub API を直接読みます。読み取り専用トークンは、各端末のブラウザにだけ保存されます

## 使い方

1. GitHub の Settings → Developer settings → Fine-grained tokens でトークンを作る
   - Repository access: 見たいリポジトリ（`Kei-bg/ai-team`、`Kei-bg/hex-game` など）だけを選ぶ
   - Permissions: Issues・Pull requests・Metadata を **Read-only**
   - 担当モデルを出すため、`Kei-bg/ai-team` には Contents も **Read-only** で付ける（役割カード `team/roles/*.md` を読む）
2. 公開URLを開き、「設定」にトークンを貼って保存する（端末ごとに1回）
3. 対象リポジトリは「設定」で1行に1つずつ追加・削除できる

## 画面

- 上のタブで「サマリー」とリポジトリごとの画面を切り替える。URL の `#hex-game` などでブックマークできる
- 担当モデルは、ai-team の役割カード（`engine` / `fallback` / `cross_review_engine`）から表示する
- 件ごとのモデルは、AIが書き込みの末尾に残す署名（ai-team `team/rules.md` 5.4）から表示する。署名が無いものは「?」つきの推定
- キャラクターの見た目はモデルごと、机の上の道具は役割ごとに変わる。絵は `index.html` の `ART` にまとまっている

トークン未設定のときは、サンプルデータで表示します。

## 注意

- このリポジトリは公開されています。トークン、Issue の中身、そのほかの非公開情報をコミットしないでください
