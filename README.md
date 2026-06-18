# pr-review-notify

GitHub の PR でレビュー依頼を出しても本人が気づかない問題を解決する、**汎用の再利用可能ワークフロー集**。
`pull_request: review_requested` を起点に、Slack / Discord へ通知し、設定すれば**本人を個別メンション（ping）**する。

どのリポジトリからも 2〜3 行の `uses:` で呼び出せる。Slack 版・Discord 版の両方を用意。

## できること

- レビュー依頼イベント（`review_requested`）の発火を検知して通知
- `user_map`（GitHub login → Slack/Discord のユーザー ID）を渡すと、本人を `<@id>` でメンションして push 通知を届ける
- マップ未設定でも `@github_login` のテキストでチャンネル投稿
- 個人レビュアー / チームレビュアー（`requested_team`）の両対応
- ja / en メッセージ切り替え

## クイックスタート

### 1. Webhook URL を用意する

| 通知先 | Webhook の作り方 |
|---|---|
| Discord | チャンネル設定 → 連携サービス → ウェブフック → 新しいウェブフック → URL をコピー |
| Slack | Slack App を作成 → Incoming Webhooks を有効化 → チャンネルを選んで URL を取得 |

### 2. 利用側リポジトリに Secret を登録

- Discord: `DISCORD_WEBHOOK_URL`
- Slack: `SLACK_WEBHOOK_URL`

（Settings → Secrets and variables → Actions）

### 3. 呼び出しワークフローを置く

利用側リポジトリの `.github/workflows/review-notify.yml`（名前は任意）に置く。

**Discord:**

```yaml
on:
  pull_request:
    types: [review_requested]

jobs:
  notify:
    uses: maton369/pr-review-notify/.github/workflows/notify-discord.yml@v1
    secrets:
      webhook_url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    with:
      user_map: '{"maton369":"123456789012345678"}'
```

**Slack:**

```yaml
on:
  pull_request:
    types: [review_requested]

jobs:
  notify:
    uses: maton369/pr-review-notify/.github/workflows/notify-slack.yml@v1
    secrets:
      webhook_url: ${{ secrets.SLACK_WEBHOOK_URL }}
    with:
      user_map: '{"maton369":"U012ABCDEF"}'
```

完全なサンプルは [`examples/`](./examples) を参照。

## 入力 / シークレット

| 種別 | 名前 | 必須 | 説明 |
|---|---|---|---|
| secret | `webhook_url` | ✅ | 通知先の Incoming Webhook URL |
| input | `user_map` | – | `{"github_login":"platform_user_id"}` の JSON 文字列。本人メンション用 |
| input | `username` | – | Webhook の表示名 |
| input | `lang` | – | `ja`（既定）/ `en` |

## 本人メンション用 ID の調べ方

- **Discord ユーザー ID**: 設定 → 詳細設定 → 開発者モードを ON → ユーザーを右クリック →「ユーザー ID をコピー」（数字）
- **Slack メンバー ID**: プロフィール →「…（その他）」→「メンバー ID をコピー」（`U` で始まる）

`user_map` を設定しない場合は個人 ping されず、`@github_login` のテキスト表示になる。

## 仕組み / セキュリティ

- イベントのタイトルや本文は `run:` スクリプトに直接展開せず **`env:` 経由**で渡し、ペイロードは `jq` で組み立てる（スクリプトインジェクション対策）。
- チェックアウト不要・依存ゼロ（`jq` / `curl` は ubuntu ランナー標準）。

## Slack 公式 App という選択肢

Slack を使うなら、自前 Webhook より **GitHub 公式 Slack App** の方が確実かつコードゼロでレビュー依頼を本人へ届けられる。

```text
/github subscribe owner/repo pulls reviews   # チャンネル購読
/github signin                                # 各自が GitHub↔Slack を連携 → レビュー依頼が DM で届く
```

Discord 公式連携にはこの個人 DM 機能が無いため、Discord で本人メンションしたい場合は本リポジトリのワークフローを使う。

## バージョニング

`@v1` のように major タグで固定して使う。
