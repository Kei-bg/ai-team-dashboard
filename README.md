# ai-team-dashboard

AIチーム（`Kei-bg/ai-team`）の状態を1画面で見る、読み取り専用のダッシュボードです。GitHub Pages で配信します。

- 公開URL: https://kei-bg.github.io/ai-team-dashboard/
- このリポジトリにあるのは画面（`index.html`）だけです。Issue などのデータは含みません
- データは、ブラウザから GitHub API を直接読みます。読み取り専用トークンは、各端末のブラウザにだけ保存されます

## 使い方

1. GitHub の Settings → Developer settings → Fine-grained tokens でトークンを作る
   - Repository access: 見たいリポジトリ（`Kei-bg/ai-team`、`Kei-bg/hex-game` など）だけを選ぶ
   - Permissions: Issues・Pull requests・Metadata を **Read-only**
2. 公開URLを開き、「設定」にトークンを貼って保存する（端末ごとに1回）
3. 対象リポジトリは「設定」で1行に1つずつ追加・削除できる

トークン未設定のときは、サンプルデータで表示します。

## 注意

- このリポジトリは公開されています。トークン、Issue の中身、そのほかの非公開情報をコミットしないでください
