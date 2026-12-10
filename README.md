# DLC-Bert

DLC26 後期「自然言語処理を学んでみよう 〜 BERTで、文章の目的を判断するAIを作ってみる 〜」のリポジトリです。

文章を入力すると、BERTが文章の目的（操作方法についての質問／内容を知りたい質問／困りごとの相談／その他の目的）を分類し、結果と確信度をチャット形式で表示する試作を目指します。分類カテゴリは参加者みんなで考えて決めます。

> 現在は土台づくりの段階です。計画と設計は `docs/` を参照してください。

## ドキュメント

- [4カ月プランたたき台](docs/bert-4month-plan-draft.md)
- [4カ月プラン スライド（Marp）](docs/bert-4month-plan-slides.md)
- [環境構築 詳細設計書](docs/bert-environment-design-for-ms-copilot.md)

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
results へ可視化・考察を記録
↓
実験完了CommitへTagを付与
```

## リポジトリ構成

```text
DLC-Bert/
├── data/         # データの置き場所（取り扱いルールは data/README.md）
├── kaggle_line/  # Kaggleで実行する学習コード（ファイル名順）
├── tools/        # ローカルで使う検証・評価・推論・チャット試作
├── results/      # 各参加者の可視化と考察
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

## 状態

- 4カ月プランと環境構築の設計はたたき台の段階で、すり合わせ中です
- 学習データは、種データ（人間が書く）／生成AIによる拡張／ゴールデンテスト（人間だけ・学習に使わない）の3層構成を想定しています
