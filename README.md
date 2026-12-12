# my-kanbantool

自分専用の [Kanban Tool](https://kanbantool.com/) カスタマイズ用ファイルを管理するリポジトリです。
現在は CSS による見た目・レイアウトの調整のみを想定しています。

## 参考

- [kanbantool/scripts (sdk-scripts)](https://github.com/kanbantool/scripts/tree/sdk-scripts#available-scripts)

## ディレクトリ構成

```text
.
├── css/          # Kanban Tool 用のカスタム CSS
├── AGENTS.md     # AI エージェント向けガイドライン
└── README.md
```

## CSS 一覧

| ファイル | 概要 |
| --- | --- |
| （まだありません） | `css/` 配下に追加予定 |

## Kanban Tool への適用方法

1. 対象ボードの **Settings** → **Power-Ups** → **Developer Tools** を有効にします。
2. 以下のいずれかの方法で適用します。
   - **直接貼り付け**: 使いたい `.css` ファイルの内容を Developer Tools の **CSS** 欄に貼り付ける。
   - **URL 指定**: **Enter links to the selected scripts** にホスティングした CSS の URL を指定する。
     - ※ プライベートリポジトリの場合は外部から読み込めないため直接貼り付けを使用してください。
     - ※ GitHub の `raw.githubusercontent.com` は `text/plain` として配信されるため、URL 読み込みで適用されない場合は GitHub Pages や jsDelivr（例: `https://cdn.jsdelivr.net/gh/scozima/my-kanbantool@main/css/<file>.css`）等を経由するか、直接貼り付けを利用してください。
