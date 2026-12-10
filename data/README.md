# data

データの置き場所です。詳細な仕様は [docs/bert-environment-design-for-ms-copilot.md](../docs/bert-environment-design-for-ms-copilot.md) の第5章を参照してください。

```text
data/
├── labels.json   # ラベル定義（正本。コードはここからラベルを読む）
├── sample/       # 動作確認用の少量サンプル（架空の文のみ）
├── raw/          # 作成途中のデータ（Git管理外）
└── processed/    # 学習に使う確定版データ
```

## ルール

- 実データや個人名、秘密情報を含む文を置かない
- ゴールデンテスト（人間が書いた評価専用データ）は学習に使わない
- データの作り方と版は、データカード（`docs/data-card.md`、今後作成）に記録する
