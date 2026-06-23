# biz-os-kit

フリーランス／個人事業のための「業務OS」キット。セッション運用の4コマンド、日程調整・TODO・IGクリエイティブ分析の4スキル、Obsidian「biz-OS」Vault雛形を1プラグインに同梱しています。設定ブロックを1回プロジェクト指示／CLAUDE.md に貼って記入するだけで、あなたの環境に合わせて全スキルが動きます。

個人情報はプラグイン本体に一切含まれていません。あなたの情報はプロジェクト指示／CLAUDE.md とObsidian Vaultにのみ置きます。

---

## 前提コネクタ・ツール

| 区分 | 必要なもの | 使うスキル |
|---|---|---|
| 必須 | **Google Calendar** コネクタ | start / find-slots / scheduler-todo |
| 必須 | **Obsidian**（`obsidian-mcp-tools` MCP） | start / handoff / mtg-prep / save-learnings / scheduler-todo |
| 任意 | **ffmpeg / ffprobe**（`brew install ffmpeg`） | ig-reel-ad-quality-checker |
| 任意 | **Chrome + 拡張「Image Downloader Imageye」** | ig-design-analysis |

> Google Calendar はコネクタの主カレンダーを自動取得します。カレンダーIDの手書きは不要です。

---

## 導入手順

1. **マーケットプレイス追加 → インストール**
   - Cowork / Claude デスクトップ：**Customize メニュー → Plugins タブ → Personal plugins → ＋ → Add marketplace** に `<このリポジトリのgit URL>` を追加 → `biz-os-kit` を Install
   - （Claude Code CLI の場合：`claude plugin marketplace add <git URL>` → `claude plugin install biz-os-kit`）
   - ⚠️ Cowork のチャットに `/plugin ...` と打つのは不可（Claude Code CLI 専用の書式）
2. **設定をプロジェクト指示／CLAUDE.md に記入**
   - 同梱の `config.md` 内の設定ブロックをコピーし、自分のプロジェクト指示（Cowork のプロジェクト設定）または CLAUDE.md に貼り付けて `last_name` / `vault_name` / `business_hours` / `area_tags` などを記入。空欄でも各スキルのデフォルトで動作します。
   - ⚠️ プラグイン同梱の `config.md` を直接編集しないこと（更新で消えます）。
3. **`vault-template/` の中身を自分のObsidian Vaultへコピー**
   - `TODO_Inbox.md` / `Projects/` / `Knowledge/` / `Templates/` をVaultのルートにコピー
   - Vault名を設定の `vault_name` と一致させる（既定 `biz-os`）

---

## 各スキルのクイックスタート

- **start** — `/biz-os-kit:start` で引き継ぎ・カレンダー・TODOを一括ロードし、今日の動き出し3案を提示。
- **handoff** — `/biz-os-kit:handoff` でセッション引き継ぎノートをObsidianに作成し、次回開始プロンプトを出力。
- **mtg-prep** — `/biz-os-kit:mtg-prep` でMTG確認事項リスト（9セクション）をObsidianに作成。
- **save-learnings** — `/biz-os-kit:save-learnings` で今回の学びをメモリ/Obsidian/skillに振り分け保存。
- **find-slots** — 先方の日程依頼文を貼ると、空き枠から候補を抽出し返信メール本文を生成。
- **scheduler-todo** — 「明日10時に内見」「資料準備しておく」などを Calendar / TODO_Inbox に自動振り分け。
- **ig-reel-ad-quality-checker** — リール広告mp4を100点満点で採点（ABCD＋AI破綻＋ブランド/技術）。ffmpeg必須。
- **ig-design-analysis** — Instagramアカウントのデザイン・コピー・CTAを3段フローで分析。Chrome拡張必須。

---

## プライバシー注意

- 個人情報（氏名・メール・拠点・予約URL・案件名など）は **プロジェクト指示／CLAUDE.md とObsidian Vaultにのみ** 置いてください。
- プラグイン本体（commands / skills / vault-template）には固有情報を書き込まないこと。配布・更新のたびに全員へ伝播します。

---

## 配布＆継続同期（作者向け）

git リポジトリのルート構成：

```
<repo>/
├─ biz-os-kit/        # このプラグイン本体
└─ marketplace.json   # biz-os-kit/marketplace.json をリポジトリ直下にコピーして配置
```

- 受け取る人：Customize → Plugins → Personal plugins → ＋ → Add marketplace に `<git-url>` → `biz-os-kit` を Install → 設定をプロジェクト指示/CLAUDE.md に記入 → `vault-template/` をObsidianへ取り込み。
- 更新時：作者がリポジトリに push → 各自が update するだけで全環境同期。
- バージョンは `plugin.json` と `marketplace.json` の `version` を都度上げる（例 0.1.0 → 0.2.0）。

> 同梱の `marketplace.json` は `source: "./biz-os-kit"` を指すため、リポジトリ直下に置いてください（このプラグインフォルダの1つ上）。
