# vrc-snapshot-public

snapshot取得専用repo。役割はフォールバック用snapshot取得とdecisionの実行だけ。

- 実行: `.github/workflows/responder-fallback.yml`（snapshot生成）と `.github/workflows/responder-fallback-decision.yml`（decision）。別concurrencyで、decision・ledger・outbox commit-backを生成周期へ直列化しない
- 起動: `fetch-requests/fallback.txt` へのpush、15分schedule、workflow_dispatch
- script: ここには置かない。private repo `KagirizukiR/vrc-news-discord` をmodule path単位でsparse-checkoutし、`responder/scripts/fetch_messages.py` / `recent_decision.py` を直接実行する（repo間スクリプト重複なし、同期なし）
- データ: snapshot・read_cursorは生成workflow、decision・ledger・outbox・伝言はdecision workflowがprivate repoへcommit-backする。ここにはデータを置かない
- 必要なSecrets（値はここに書かない）: `DISCORD_BOT_TOKEN`、`PRIVATE_REPO_TOKEN`
