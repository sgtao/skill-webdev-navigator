# skill-webdev-navigator

Webアプリ開発の全工程を、**コードベースの正確な把握**に基づいて支援するClaude Skillです。

## できること

質問回答 / 改善提案 / 実装計画 / 設計 / 実装 / テスト の6モードに対応。
React・Vue・Node・Python・モノレポなど、フレームワーク・言語を問わず使えます。

## インストール

#### 1. リポジトリをクローン

```sh
git clone https://github.com/sgtao/skill-webdev-navigator.git
cd skill-webdev-navigator
```

#### 2. インストールスクリプトを実行

```sh
# Claude Code の場合：スキルフォルダを ~/.claude/skills/ へコピー
bash scripts/install.sh

# Claude.ai の場合：ZIP ファイルを生成
bash scripts/install.sh --zip
```

#### 3. Claude.ai の場合：ZIP をアップロード

生成された ZIP ファイルを [カスタマイズ › スキル](https://claude.ai/customize/skills) に追加してください。

---

## ファイル構成

```
webdev-navigator/
├── SKILL.md                          # エントリポイント（鉄則・モード判定）
└── references/
    ├── codebase-analysis.md          # Phase 0: コード把握プロトコル
    ├── mode-playbooks.md             # 各モードの手順・出力テンプレート
    └── quality-gates.md             # 完了前品質チェックリスト
```

## 使い方例

- 「このコードの構成を把握して」→ Deep Scan + 把握サマリー出力
- 「リファクタリングしたい」→ 改善提案リストを提示（実装は合意後）
- 「〇〇機能を追加して」→ 計画確認 → 実装 → 品質ゲート検証

## ライセンス

MIT

---

🤖 Built with [Claude.ai](https://claude.ai/)
