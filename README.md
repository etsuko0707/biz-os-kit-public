# biz-os-kit marketplace

`biz-os-kit` プラグインを配布する私的マーケットプレイスのリポジトリです。

## 構成

```
.
├─ .claude-plugin/
│   └─ marketplace.json   # マーケットプレイス定義（source: ./biz-os-kit）※この場所が必須
├─ biz-os-kit/            # プラグイン本体（4コマンド＋4スキル＋Vault雛形）
└─ biz-os-kit_配布手順.md  # セットアップ手順
```

> マーケットプレイスのマニフェストは **必ず `.claude-plugin/marketplace.json`** に置きます（リポジトリ直下の素の `marketplace.json` は認識されません）。

## 追加・インストール（Cowork / Claude デスクトップ）

Cowork のチャットに `/plugin ...` と打っても動きません。**Customize メニュー → Plugins タブ → Personal plugins → ＋ → Add marketplace** から、このリポジトリのURLを追加し、`biz-os-kit` を Install してください。

その後 `biz-os-kit/config.md` を記入し、`biz-os-kit/vault-template/` の中身をObsidian Vaultへコピーします。詳細は `biz-os-kit/README.md` と `biz-os-kit_配布手順.md` を参照。

## 更新

作者がこのリポジトリに push → 各自が Plugins タブから update するだけで全環境同期。
バージョンは `biz-os-kit/.claude-plugin/plugin.json` と `.claude-plugin/marketplace.json` の `version` を都度上げる。
