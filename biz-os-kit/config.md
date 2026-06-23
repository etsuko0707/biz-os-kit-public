# biz-os-kit 設定テンプレ（プロジェクト指示／CLAUDE.md に貼って使う）

> **使い方**：下の「設定ブロック」をコピーして、**自分のプロジェクト指示（Cowork のプロジェクト設定）または CLAUDE.md に貼り付け**、実値を記入してください。
> 各スキルはそこに書かれた値を参照します。空欄のままでも各スキル記載のデフォルトで動作します。
>
> ⚠️ **このファイル（プラグイン同梱の config.md）を直接編集しないでください。** インストール実体はバージョン別キャッシュに置かれるため、プラグイン更新（例 0.2.0→0.3.0）で記入が消えます。設定は必ず「更新で消えない自分のプロジェクト指示／CLAUDE.md」に置くこと。
> 個人情報（氏名・予約URL・拠点・ブランド情報）はこの設定ブロックと Obsidian Vault にのみ置き、配布リポジトリには戻さないこと。

---

## 設定ブロック（ここからコピー）

```
# biz-os-kit 設定
## 基本
- display_name:            # 表示名（例: 田中）
- last_name:               # メール名乗り（例: 田中）※find-slots用。空なら名乗りを省略
- timezone: Asia/Tokyo     # タイムゾーン
- vault_name: biz-os       # Obsidian Vault名

## カレンダー（find-slots / scheduler-todo）
- business_hours: 10:00-18:00   # 既定の探索時間帯
- min_meeting_min: 60           # 最小MTG長（分）
- default_slot_count: 5         # 候補提示数
- booking_url:                  # Google予約ページURL（空なら案内文段落ごと省略）
- home_base:                    # 拠点市区町村（空なら移動考慮オフ）
- travel_buffer: off            # on/off（対面の移動バッファ）

## TODO分類タグ（scheduler-todo）※自分の領域に置換
- area_tags: ["#work", "#personal", "#idea"]   # 例。自由に定義
- project_tag_format: "@クライアント名"

## ブランド／コンプラ（ig-reel-ad-quality-checker）
- brand_style:             # 色・フォント・トンマナ（例: 暖色/明朝heavy）
- industry:                # 業種（例: 美容サロン／不動産／飲食）
- compliance_ng_words:     # 自社業界のNG表現（例: 薬機法「効果」「治る」等）
```
