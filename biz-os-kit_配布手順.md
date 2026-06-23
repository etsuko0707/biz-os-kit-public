# biz-os-kit 配布手順（GitHub / Private）

このリポジトリ（`biz-os-kit-dist/`）を GitHub の **private** リポジトリとして push し、
マーケットプレイス追加（Cowork は Customize → Plugins → Add marketplace、CLI は `claude plugin marketplace add`）で複数デバイス・別アカウントへ配布・同期する手順です。

---

## A. 作者（あなた）が初回に1回だけやること

ローカルの git init とコミットは Cowork 側で実行済みです（このフォルダ）。
あとは GitHub に private リポジトリを作って push するだけ。お手元のターミナルで実行してください。

### A-1. GitHub CLI（gh）がある場合（推奨・最速）

```bash
cd "/Users/etsuko/Documents/Claude/Projects/free-lance/biz-os-kit-dist"
gh repo create biz-os-kit-dist --private --source=. --remote=origin --push
```

これで private リポジトリ作成＋push まで一括完了。

### A-2. gh が無い場合（Webで作成 → push）

1. https://github.com/new で **Private** を選び、リポジトリ名 `biz-os-kit-dist` を作成（READMEは付けない）
2. 作成後に表示される `<git-url>`（例: `git@github.com:<user>/biz-os-kit-dist.git`）を使って：

```bash
cd "/Users/etsuko/Documents/Claude/Projects/free-lance/biz-os-kit-dist"
git remote add origin <git-url>
git branch -M main
git push -u origin main
```

---

## B. 受け取る人（別デバイス・別アカウント含む）

```
Cowork: Customize → Plugins → Personal plugins → ＋ → Add marketplace に <git-url> を追加 → biz-os-kit を Install
（チャットに /plugin と打つのは Claude Code CLI 専用で、Cowork では不可）
```

その後：
1. 同梱 `biz-os-kit/config.md` の設定ブロックをコピーし、自分のプロジェクト指示／CLAUDE.md に貼って記入（`last_name` / `vault_name` / `business_hours` / `area_tags` など）。※プラグイン同梱の config.md は直接編集しない（更新で消える）
2. `biz-os-kit/vault-template/` の中身を自分のObsidian Vaultルートへコピーし、`vault_name` を一致させる

> private リポジトリを add するには、その GitHub アカウントがリポジトリへのアクセス権を持っている必要があります。
> 他人に配る場合は Collaborator 追加、または Organization 配下に置いてメンバーへ共有してください。

---

## C. 更新（継続同期）

1. プラグインを直して `biz-os-kit/.claude-plugin/plugin.json` と `marketplace.json` の `version` を上げる（例 0.1.0 → 0.2.0）
2. `git add -A && git commit -m "vX.Y.Z" && git push`
3. 受け取る人は `/plugin` メニューから update するだけで全環境同期

---

## メモ

- マーケットプレイス定義は **`.claude-plugin/marketplace.json`** に置いています（`source: "./biz-os-kit"` を指す）。リポジトリ直下の素の `marketplace.json` は認識されないため注意。
- `biz-os-kit.plugin` は単体配布用の参考パッケージ。git 配布では使わなくても構いません。
