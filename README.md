# Doc Sync Advisor

> git pushの前にドキュメント更新を提案するClaude Codeスキル

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-blue)](https://code.claude.com/)

## 概要

Doc Sync Advisorは、コード変更時に関連ドキュメントの更新を自動提案するClaude Codeスキルです。LLMを活用して：

- 🔍 **コードとドキュメントの自動マッピング** - 関連性を推論して自動生成
- 📊 **影響範囲の特定** - git diffから変更内容を分析
- ✍️ **具体的な修正文の生成** - 「ここをこう書き換えてください」形式で提案
- 🎯 **優先度別の提示** - Critical/High/Medium/Lowで分類

## 機能

### 🤖 自動マッピング生成

初回実行時に、プロジェクトの構造を分析してコードとドキュメントの関連性を自動生成します。

### 📝 具体的な修正提案

単なる警告ではなく、以下のような具体的な修正を提案：

```markdown
## 📄 docs/api/user.md

### 🔴 Critical - 公開API変更

**行 42-45**: ユーザー認証メソッドのシグネチャが変更されました

**現在の記述**:
> `authenticate(username, password)` メソッドを使用してログインします。

**推奨される修正**:
> `authenticate(credentials)` メソッドを使用してログインします。
> `credentials` オブジェクトは `{username: string, password: string, options?: AuthOptions}` の形式です。

**理由**:
`src/auth/authenticator.ts` で、引数が個別のパラメータからcredentialsオブジェクトに変更されました。

**所要時間**: 約3分
```

### 🎨 優先度別の分類

- **🔴 Critical**: 公開APIの変更、破壊的変更
- **🟡 High**: 新機能、重要な変更
- **🟠 Medium**: 内部実装の変更
- **🟢 Low**: リファクタリング、小さな修正

## インストール

### Claude Codeから直接インストール

```bash
/plugin install doc-sync-advisor@github:MaekawaAo0604/doc-sync-advisor
```

### ローカルでのテスト（開発者向け）

```bash
# リポジトリをクローン
git clone https://github.com/MaekawaAo0604/doc-sync-advisor.git
cd doc-sync-advisor

# Claude Codeのスキルディレクトリにシンボリックリンクを作成
ln -s "$(pwd)/skills/doc-sync-advisor" ~/.claude/skills/doc-sync-advisor
```

## 使い方

### 基本的な使用方法

```bash
# git commit後、pushする前に実行
/doc-sync-advisor
```

### オプション

```bash
# 自動適用モード（Low/Medium優先度の変更を自動適用）
/doc-sync-advisor --auto-approve
```

## ワークフロー

1. **コード変更** - 通常通りコードを変更
2. **git commit** - 変更をコミット
3. **スキル実行** - `/doc-sync-advisor` を実行
4. **提案確認** - ドキュメント更新の提案を確認
5. **修正適用** - 提案に従ってドキュメントを更新
6. **git push** - コードとドキュメントをまとめてpush

## 動作環境

- Claude Code v1.0.0以降
- Git リポジトリ（git diffを使用）
- 任意のプログラミング言語（言語非依存）

## マッピングファイル

初回実行時、`~/.claude/skills/doc-sync-advisor/mappings/code-doc-mapping.json` に自動生成されます。

手動で編集してカスタマイズすることも可能：

```json
{
  "version": "1.0.0",
  "lastUpdated": "2026-02-17",
  "mappings": [
    {
      "codePattern": "src/**/*.ts",
      "relatedDocs": ["docs/api/*.md", "README.md"],
      "priority": "high",
      "analysisRules": {
        "checkPublicAPI": true,
        "checkExamples": true
      }
    }
  ]
}
```

## 例

詳しい使用例は [examples](./examples/) ディレクトリを参照してください。

## ライセンス

MIT License - 詳細は [LICENSE](LICENSE) をご覧ください。

## 貢献

バグ報告や機能リクエストは [Issues](https://github.com/MaekawaAo0604/doc-sync-advisor/issues) からお願いします。

プルリクエストも歓迎します！

## サポート

- 📖 [詳細なリファレンス](./skills/doc-sync-advisor/reference.md)
- 💬 [Issues](https://github.com/MaekawaAo0604/doc-sync-advisor/issues)
- 🌟 気に入ったらスターをお願いします！

## 関連リンク

- [Claude Code](https://code.claude.com/)
- [Claude Code Plugin ドキュメント](https://code.claude.com/docs/en/plugins.md)
