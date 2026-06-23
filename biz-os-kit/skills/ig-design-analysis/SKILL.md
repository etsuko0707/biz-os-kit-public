---
name: ig-design-analysis
description: Instagram他社アカウントのデザイン・コピー・CTAをハイブリッド3段フロー（拡張DL→MCPメタ取得→ローカル視覚分析）で一気通貫分析するスキル。以下の場面で必ず使用すること：- ユーザーがInstagramアカウントURL（https://www.instagram.com/[username]/）を貼り付け、「分析して」「デザイン分析」「IG競合分析」「トンマナ分析」「キャプション分析」「CTA分析」と言われたとき - 「@[username] の世界観を見たい」「このIGの投稿パターンを抽出して」と言われたとき - 競合・参考アカウントの横断比較を求められたとき - 自社案件でIGベンチマーク分析が必要なとき - 「Canvaテンプレ設計のため参考IGを分解して」と言われたとき
---

# ig-design-analysis

Instagram他社アカウントを **ハイブリッド3段フロー** で一気通貫分析するスキル。Chrome MCP単独では画像本体取得不可（Cookie保護）のため、拡張DL→MCPメタ取得→ローカル視覚分析の三段運用を確立。1アカウント約5分。

## いつ使う

- 自社案件で競合IGをベンチマークするとき
- ローカルビジネス系IGの世界観・CTA・キャプション構造を分解するとき（不動産・地方賃貸などは適用例）
- Canvaテンプレ設計の前段で参考アカウントを分解するとき
- 横断比較表を作るための1件目分析（→ 2〜3件目を同フローで分析→比較表）

## 前提・準備

### ユーザー側で1回だけ事前準備
1. Chrome拡張 **「Image Downloader Imageye」** をインストール
   - https://chromewebstore.google.com/detail/image-downloader-imageye/agionbommeaifngbhincahgmoflcikhm
2. DL先フォルダを `~/Downloads/Instagram/[username]/` で固定

### Claude側で前提とすること
- Chrome MCP（`mcp__Claude_in_Chrome__*`）が接続済み
- 視覚分析は **必ずローカルファイル経由**（screenshot/Canvas DataURLは Instagram の Cookie保護で `[BLOCKED]` 返却）

## ハイブリッド3段フロー

| ステップ | 担当 | ツール | 所要時間 |
|---|---|---|---|
| 1. 画像DL | ユーザー | Chrome拡張「Image Downloader Imageye」 | 約1分 |
| 2. プロフィール＋投稿リスト取得 | Claude | `javascript_tool`（meta[name="description"]、a[href*="/p/"] のalt属性） | 約30秒 |
| 3. キャプション全文取得 | Claude | `navigate` → `javascript_tool`（個別投稿の og:description） | 約1分 |
| 4. 視覚分析 | Claude | `Read`（ローカル画像12枚） | 約2分 |
| 5. レポート | Claude | `Write` → `present_files` | 約1分 |
| **合計** | - | - | **約5分／1アカウント** |

## 使い方（Claude側）

ユーザーから以下が入力されたら起動：
- 対象アカウントURL（例: `https://www.instagram.com/[username]/`）
- 画像DL先フォルダ（例: `~/Downloads/Instagram/[username]/`）

### Step 1: プロフィール＋投稿メタ取得（MCP）

```javascript
// navigate → 3-5秒wait → 以下JS実行
const profile = document.querySelector('meta[name="description"]')?.content;
const posts = Array.from(document.querySelectorAll('a[href*="/p/"]')).slice(0, 12).map(a => ({
  url: a.href,
  alt: a.querySelector('img')?.alt || ''
}));
return { profile, posts };
```

### Step 2: 個別投稿のキャプション全文取得（MCP）

各投稿URLへ `navigate` → 3秒wait → `javascript_tool` で：
```javascript
return document.querySelector('meta[property="og:description"]')?.content;
```
※ハッシュタグ・いいね数・コメント数まで完全取得可能

### Step 3: ハイライト・タブ・外部リンク（CTA構造）

プロフィールページで：
```javascript
const highlights = Array.from(document.querySelectorAll('header section a, [role="presentation"] [role="button"]'))
  .map(el => ({ text: el.textContent?.trim(), href: el.href }));
const externalLink = document.querySelector('header a[target="_blank"], a[href*="linktr"], a[href*="lit.link"]')?.href;
return { highlights, externalLink };
```

### Step 4: ローカル画像視覚分析

`~/Downloads/Instagram/[username]/` の画像12枚を `Read` で読み込み、以下の軸で分解：
- **配色**：ベース色／差し色／文字色／パレット3色推定
- **タイポ**：見出しフォント傾向（ゴシック/明朝、字幅、ウェイト）
- **レイアウト型**：物件単体型／情報整理型／事例集型／引用型 などのパターン分類
- **テキスト密度**：1枚あたりの文字量と情報レイヤー数
- **共通モチーフ**：背景処理・余白・写真の質感

### Step 5: 統合レポート出力

Markdownで以下構造のレポートを生成し、`outputs/IG_デザイン分析_[username].md` として `present_files`：

```markdown
# IG デザイン分析: @[username]

## サマリー（3行）
## プロフィール構造（バイオ / 外部リンク / ハイライト）
## 投稿パターン分類（配色 / タイポ / レイアウト3型）
## キャプション4ブロック型テンプレ抽出
  - フック → 本文 → エンゲCTA → ブランド文 → オフ+オンCTA → ハッシュタグ
## CTA動線まとめ（外部リンク／ハイライト／プロフィールタブ）
## 自社事業への転用案
  - 該当案件名
  - フックテンプレ10本
  - カラーパレット3案
  - Canvaテンプレ叩き
```

## フロー分岐ルール

| アカウントタイプ | 推奨フロー |
|---|---|
| テキスト主体型（ノウハウ系） | MCP単独で十分（画像DLスキップ可） |
| ビジュアル主体型（物件・商品系） | ハイブリッド3段フロー必須 |
| 混合型（ブランド系） | ハイブリッド推奨 |

## 既知の制約（再確認）

- ❌ Chrome MCP `screenshot` → Instagramは document_idle 未到達で取得不可
- ❌ Canvas DataURL返却 → Cookie保護で `[BLOCKED]`
- ❌ 画像CDN直URL → 同上
- ✅ DOM経由のmeta/alt/og:description → 取得可能
- ⚠️ ナビ後は必ず **3-5秒wait** を入れる（遅延ロード対策）

## コスト目安

- 1アカウント: 約 30K-50K tokens（画像12枚 Read が支配的）
- 5アカウント横断比較: 1セッション完結はリスク、2セッション分割を推奨

> 関連の運用メモ（4ブロック型キャプションテンプレ、競合テキスト分析ワークフロー等）は各自 Vault に追記すること。
