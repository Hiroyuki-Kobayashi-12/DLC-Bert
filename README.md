# DLC-Bert

DLC26 後期「自然言語処理を学んでみよう 〜 BERTで、文章の目的を判断するAIを作ってみる 〜」のリポジトリです。

文章を入力すると、BERTが文章の目的（操作方法についての質問／内容を知りたい質問／困りごとの相談／その他の目的）を分類し、結果と確信度をチャット形式で表示する試作を目指します。分類カテゴリは参加者みんなで考えて決めます。

> 現在は土台づくりの段階です。計画と設計は `docs/` を参照してください。

## ドキュメント

- [4カ月プラン](docs/bert-4month-plan.md)
- [4カ月プラン スライド（Marp）](docs/bert-4month-plan-slides.md)
- [環境構築の設計書](docs/bert-environment-design-for-ms-copilot.md)
- [現状説明スライド（Marp）](docs/bert-current-status-slides.md)
- [Marpテンプレート](docs/slide-template/Slide.md)（各回の資料と最終まとめスライドはMarpで作ります。様式の説明は [design.md](docs/slide-template/design.md)）

スライドは、VS Codeに「Marp for VS Code」拡張機能を入れてファイルを開き、プレビュー（`Ctrl + Shift + V`）で確認できます。図解にHTMLを使っているため、初回にHTML有効化を聞かれたら有効にしてください（設定の「Markdown > Marp: Enable HTML」でも切り替えられます）。

## 実験の流れ（前期・顔検出の型を踏襲）

```text
VS Codeで実験コードを準備
↓
自分の実験Branch（sandbox/<GitHubユーザー名>）へCommit・Push
↓
Kaggleで自分の実験BranchをClone
↓
kaggle_line をファイル名順に実行して学習
↓
学習成果物をローカルへ取得
↓
tools で数値評価
↓
results/<GitHubユーザー名>/ へ可視化・考察を記録
↓
実験完了CommitへTagを付与
```

## リポジトリ構成

```text
DLC-Bert/
├── data/         # データの置き場所（取り扱いルールは data/README.md）
├── kaggle_line/  # Kaggleで実行する学習コード（ファイル名順）
├── tools/        # ローカルで使う検証・評価・推論・チャット試作
├── results/      # 各参加者の可視化と考察（results/<GitHubユーザー名>/ の下に各自置きます）
├── docs/         # 計画・設計・ガイド類
└── README.md
```

## 運用の基本原則

1. 日常の実験は、自分の実験Branch（`sandbox/<GitHubユーザー名>`）内で行う
2. Kaggleで使用するコードは、事前にCommit・Pushする
3. Kaggleでは、GitHub上の自分の実験BranchをCloneする
4. Cloneした `kaggle_line` をファイル名順に実行する
5. Kaggle上だけにコード変更を残さない
6. 学習後は、共通評価スクリプトで数値評価する
7. 各自で評価結果を可視化し、結果を説明できる状態にする
8. `main` は初期環境と年度ごとの整理に使用し、日常の実験では操作しない
9. 大容量データ、モデル、秘密情報、個人情報をGitHubへ登録しない
10. 参加人数は固定しません。各自の実験Branchと `results/<GitHubユーザー名>/` フォルダで進めるため、何人来ても大丈夫です
11. 最終テスト用データはKaggleの学習では使わず、ローカルの評価だけで使います

## 状態

- 4カ月プランは [docs/bert-4month-plan.md](docs/bert-4month-plan.md) を土台に、参加者と相談しながら具体化していきます
- 学習データは、種データ（参加者が自分で考えた文）／生成AIによる拡張／最終テスト用データ（学習や改善には使わない）の3種類を意識して、少しずつ増やしていく想定です
