# Vault運用ガイド（biz-OS 憲法）

このVaultは、フリーランス／個人事業の案件・ナレッジ・TODOを一元管理するための「biz-OS」設計の雛形です。
biz-os-kit プラグインの各スキル（start / handoff / mtg-prep / save-learnings / scheduler-todo / find-slots）と連動します。

> Vault名はプロジェクト指示／CLAUDE.md の biz-os-kit 設定 `vault_name`（既定 `biz-os`）に合わせてください。

## 1. フォルダ構造

```
{vault_name}/
├─ TODO_Inbox.md          # すべてのTODOの受け皿（scheduler-todo が書き込む）
├─ Projects/              # 案件ごとのフォルダ
│   └─ [案件名]/
│       ├─ 01_キックオフ_確認事項リスト_YYYY-MM-DD.md
│       ├─ 02_セッション引き継ぎ_YYYY-MM-DD.md
│       └─ 0X_...                  # 連番で追記
├─ Knowledge/             # 横断ナレッジ・運用ガイド
│   ├─ Vault運用ガイド.md           # 本ファイル
│   └─ scheduler-todo運用ガイド.md
└─ Templates/             # 各コマンドが生成する構造の素テンプレ
    ├─ handoff.md
    ├─ mtg-prep.md
    └─ frontmatter.md
```

## 2. 命名規約

- 案件ノートは `Projects/[案件名]/0X_種別_YYYY-MM-DD.md`
- 先頭の `0X` は **案件フォルダ内の連番**（01, 02, 03…）。種別が変わっても連番は継続する
- 種別例：`キックオフ_確認事項リスト` / `セッション引き継ぎ` / `MTGメモ` / `提案書ドラフト` / `意思決定ログ`
- 日付は常に `YYYY-MM-DD`（ゼロ埋め）

## 3. frontmatter標準

全ノート先頭に YAML を置く（詳細は `Templates/frontmatter.md`）：

```yaml
---
案件: [案件名]
種別: [セッション引き継ぎ / MTGアジェンダ / 提案書 など]
作成日: YYYY-MM-DD
ステータス: [進行中 / 待機中 / 完了 など]
関連: "[[他ノート1]]", "[[他ノート2]]"
---
```

## 4. タグ運用

- 領域タグ：biz-os-kit 設定の `area_tags`（例 `#work` `#personal` `#idea`）
- プロジェクトタグ：`@client` 形式（biz-os-kit 設定の `project_tag_format`）
- TODO は領域タグ必須・プロジェクトタグ任意

## 5. セッション運用サイクル

```
[開始] /start        → 引き継ぎ・カレンダー・TODOを一括ロード、今日の動き出しを3案提示
   ↓ （作業）
[終了] /handoff      → Projects/[案件名]/ に引き継ぎノートを作成、次回開始プロンプトを出力
   ↓
[学び] /save-learnings → 汎用知見をmemory/Obsidian/skillに振り分けて保存
```

- MTG前は `/mtg-prep` で確認事項リストを作成
- 日々の予定・TODOは `scheduler-todo` で Calendar / TODO_Inbox に振り分け
- 面談日程の調整依頼が来たら `find-slots` で候補＋返信メールを生成

## 6. TODO_Inbox 運用と scheduler-todo の振り分け

- すべての思いつき・タスクはまず `TODO_Inbox.md` に入れる
- 日時が明確なものは Calendar へ、期限つき作業は「📅 期限あり」へ、思いつきは「💡 いつか」へ
- 詳細は `Knowledge/scheduler-todo運用ガイド.md` を参照

## 7. 運用メモ

- 案件固有の判断軸・人物メモなどは、各案件フォルダに追記する（※運用メモは各自追記）
- 汎用化できる知見は `/save-learnings` で Knowledge やメモリへ昇格させる
