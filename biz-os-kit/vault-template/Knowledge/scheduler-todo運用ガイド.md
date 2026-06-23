# scheduler-todo 運用ガイド

`scheduler-todo` スキルが `TODO_Inbox.md` と Google Calendar に書き込むときのフォーマット例集と振り分け基準。

## TODOエントリのフォーマット

```markdown
- [ ] {タスク内容} #{領域タグ} [due:: YYYY-MM-DD] [priority:: A/B/C]
```

### 記入例

```markdown
- [ ] 見積書を送る #work @client-a [due:: 2026-01-15] [priority:: A]
- [ ] 請求テンプレを整える #work [priority:: B]
- [ ] 新サービスの構想メモ #idea [priority:: C]
- [ ] 健康診断を予約 #personal [due:: 2026-02-01]
```

## 振り分け基準

| 入力の性質 | 行き先 |
|---|---|
| 日時が明確（「明日10時」「○月○日○時」） | Google Calendar（予定） |
| 「今日中」「急ぎ」「ASAP」 | TODO_Inbox `## 🔥 今日 / 急ぎ` |
| 期限あり（今日以外） | TODO_Inbox `## 📅 期限あり` |
| 期限なし・近いうち | TODO_Inbox `## 📋 通常 / バックログ` |
| 「いつか」「思いつき」「アイデア」 | TODO_Inbox `## 💡 いつか / アイデア` |

## 領域タグの設計

config.md の `area_tags` に自分の活動領域を定義する。例：

- 単一事業：`["#work", "#personal", "#idea"]`
- 複数案件並走：`["#work", "#side", "#study", "#personal", "#idea"]`

プロジェクト単位で追うなら `@client-a` のようなプロジェクトタグを併用する。

## 優先度

- `A`：最優先（今日中／納期直前）
- `B`：通常（デフォルト・省略時）
- `C`：低（時間あれば）

## 注意

- 相対日付（明日／来週）は必ず today を起点に絶対日付へ変換してから書き込む
- 一括移行（メモ群の貼り付け）はプレビュー→承認後に書き込む
