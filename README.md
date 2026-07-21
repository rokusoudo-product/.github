# .github — rokusoudo-product 組織共通設定

このリポジトリは GitHub の「デフォルト コミュニティ ヘルス ファイル」置き場です。
ここに置いたファイルは、**org 内の全リポジトリ**（独自の同種ファイルを持たないもの）に自動適用されます。

## 提供中のもの

| ファイル | 内容 |
|---------|------|
| `.github/ISSUE_TEMPLATE/spec.yml` | 📋 Spec提案（機能・修正）の Issue テンプレート。1問題=1 Issue で起票する用。 |
| `.github/ISSUE_TEMPLATE/config.yml` | Issue テンプレート選択画面の設定（空白 Issue も許可）。 |

## 運用メモ

- 個別リポジトリに独自の `.github/ISSUE_TEMPLATE/` を置くと、そのリポジトリではそちらが優先されます。
- テンプレートの構成・ラベル運用（`question` / `ready`）の正本は
  `secretary_rokusoudo` の Issue駆動ワークフロー（`ISSUE_WORKFLOW.md`）です。変更時はそちらと同期してください。
- バグ・typo など小タスクは Spec テンプレートを使わず、空白 Issue または直接修正で対応します。

> 注: この機能を private リポジトリにも効かせるため、本リポジトリは **public** にしています
> （Issue テンプレート以外の機微な内容は置かないこと）。
