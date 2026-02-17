# Doc Sync Advisor Skill

git pushの前にドキュメント更新を提案するClaude Code Skillです。

## 特徴

- 🤖 **LLM活用**: コードとドキュメントのマッピングを自動生成
- 📝 **具体的な提案**: 「ここをこう書き換えてください」形式の修正文を生成
- 🌍 **言語非依存**: git diffベースで動作（Python, TypeScript, Go, Javaなど）
- 🎯 **優先度別表示**: Critical/High/Medium/Lowで分類
- ✨ **自動適用オプション**: Low/Medium優先度の変更を自動適用可能

## インストール

このSkillは既に `~/.claude/skills/doc-sync-advisor/` にインストールされています。

## 使い方

### 基本的な使い方

```bash
# git add で変更をステージング
git add .

# Skillを実行
/doc-sync-advisor
```

### オプション付き実行

```bash
# Low/Medium優先度の変更を自動適用
/doc-sync-advisor --auto-approve
```

### 特定のファイルのみチェック

```bash
# 特定のファイルをステージング
git add src/api/user.ts

# Skillを実行
/doc-sync-advisor
```

## 初回実行

初回実行時、Skillは以下を自動実行します：

1. プロジェクトのコードとドキュメントを分析
2. マッピングファイルを自動生成
3. マッピングをユーザーに表示して確認を求める

マッピングは `~/.claude/skills/doc-sync-advisor/mappings/code-doc-mapping.json` に保存されます。

## 出力例

```markdown
# 📝 ドキュメント更新の提案

## 変更サマリー
- 変更されたファイル: 5個
- 影響を受けるドキュメント: 3個
- Critical: 1件
- High: 2件
- Medium: 1件

## 🔴 Critical

### docs/api/user.md

**行 42-45**: ユーザー認証メソッドのシグネチャが変更されました

**現在の記述**:
> `authenticate(username, password)` メソッドを使用してログインします。

**推奨される修正**:
> `authenticate(credentials)` メソッドを使用してログインします。
> `credentials` オブジェクトは `{username: string, password: string, options?: AuthOptions}` の形式です。

**理由**:
`src/auth/authenticator.ts` で、引数が個別のパラメータからcredentialsオブジェクトに変更されました。

**所要時間**: 約3分

## 🟡 High

[...]

## 🟢 Medium

[...]
```

## マッピングファイル

マッピングファイルは以下の構造です：

```json
{
  "version": "1.0.0",
  "lastUpdated": "2026-02-16",
  "mappings": [
    {
      "id": "typescript-api",
      "codePattern": "src/**/*.ts",
      "relatedDocs": ["docs/api/**/*.md", "README.md"],
      "analysisRules": {
        "checkPublicAPI": true,
        "checkExamples": true
      },
      "priority": "high"
    }
  ]
}
```

### フィールド説明

| フィールド | 説明 |
|-----------|------|
| `codePattern` | Globパターンでコードファイルを指定 |
| `relatedDocs` | 関連するドキュメントのパス（Glob対応） |
| `analysisRules` | 分析時のルール（何をチェックするか） |
| `priority` | デフォルトの優先度 |

## カスタマイズ

### マッピングの手動編集

自動生成されたマッピングを調整したい場合：

```bash
# マッピングファイルを編集
code ~/.claude/skills/doc-sync-advisor/mappings/code-doc-mapping.json
```

### 新しいマッピングルールの追加

```json
{
  "mappings": [
    {
      "id": "my-custom-rule",
      "codePattern": "src/components/**/*.tsx",
      "relatedDocs": ["docs/components/**/*.md"],
      "analysisRules": {
        "checkProps": true,
        "checkExamples": true
      },
      "priority": "high"
    }
  ]
}
```

## Git Hookとの統合（オプション）

pre-push hookで自動実行したい場合：

```bash
# .git/hooks/pre-push を作成
cat > .git/hooks/pre-push << 'EOF'
#!/bin/bash
echo "📝 ドキュメント更新をチェック中..."
# Claude Code CLIでSkillを実行
# （実装は今後追加予定）
EOF

chmod +x .git/hooks/pre-push
```

## トラブルシューティング

### マッピングファイルが見つからない

```bash
# マッピングファイルを削除して再生成
rm ~/.claude/skills/doc-sync-advisor/mappings/code-doc-mapping.json
/doc-sync-advisor
```

### マッピングが正しくない

1. マッピングファイルを手動編集
2. または、削除して再生成

### Skillが実行されない

```bash
# Skillのリストを確認
ls -la ~/.claude/skills/

# SKILL.mdが存在するか確認
cat ~/.claude/skills/doc-sync-advisor/SKILL.md
```

## ファイル構成

```
~/.claude/skills/doc-sync-advisor/
├── SKILL.md                           # メインSkill定義
├── README.md                          # このファイル
├── mappings/
│   ├── template.json                  # マッピングテンプレート
│   └── code-doc-mapping.json         # 自動生成されるマッピング（初回実行後）
└── scripts/
    └── analyze-and-suggest.py         # （オプション）補助スクリプト
```

## 貢献

このSkillは個人用Skillです。改善提案がある場合は、マッピングルールやSKILL.mdを直接編集してください。

## ライセンス

MIT

---

**開発者**: Claude Code + あなた
**バージョン**: 1.0.0
**最終更新**: 2026-02-16
