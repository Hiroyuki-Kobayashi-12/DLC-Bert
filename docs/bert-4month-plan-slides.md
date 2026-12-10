---
marp: true
theme: default
paginate: true
size: 16:9
header: "セクション名"
footer: "このスライドの結論を1行で（青字）"
style: |
  section {
    background-color: #fdfdfe;
    background-image:
      repeating-linear-gradient(115deg, rgba(255,255,255,0.05) 0 2px, rgba(255,255,255,0) 2px 14px),
      linear-gradient(115deg, rgba(14,40,65,0.97) 0%, rgba(21,96,130,0.93) 38%, rgba(15,158,213,0.8) 62%, rgba(21,96,130,0.5) 80%, rgba(255,255,255,0) 97%);
    background-size: 100% 84px, 100% 84px;
    background-repeat: no-repeat;
    color: #14202e;
    font-family: "Yu Gothic", "Meiryo", "Hiragino Kaku Gothic ProN", sans-serif;
    font-size: 25px;
    line-height: 1.7;
    padding: 90px 56px 70px 56px;
  }
  li { margin-bottom: 8px; }
  header {
    position: absolute; top: 20px; left: 44px;
    color: #ffffff; font-size: 27px; font-weight: 800; letter-spacing: 2px;
  }
  footer {
    position: absolute; left: 56px; right: 56px; bottom: 20px;
    border-top: 2px solid transparent;
    border-image: linear-gradient(90deg, #156082, rgba(185,198,214,0.4)) 1;
    padding-top: 9px;
    color: #0033cc; font-size: 21px; font-weight: 700;
  }
  footer::before { content: "■ "; color: #0f9ed5; font-size: 15px; vertical-align: 3px; }
  section::after { color: #333333; font-size: 16px; font-weight: 700; }
  h1 { color: #156082; font-size: 27px; font-weight: 800; text-align: left; letter-spacing: 1px; margin: 0 0 2px 0; }
  h2 { color: #14202e; font-size: 36px; font-weight: 800; text-align: left; margin: 2px 0 20px 0; border: none; }
  h2::after {
    content: ""; display: block; width: 64px; height: 4px; border-radius: 2px;
    background: linear-gradient(90deg, #156082, #0f9ed5);
    margin: 12px 0 0 0;
  }
  strong { color: #0033cc; }
  .red { color: #c81e3a; font-weight: 800; }
  table { font-size: 21px; line-height: 1.45; margin: 0 auto; border-collapse: separate; border-spacing: 0; }
  th { background: #d9e4f2; color: #14202e; font-weight: 800; border-bottom: 2.5px solid #0e2841; }
  td, th { border: 1px solid #b9c6d6; padding: 5px 12px; }
  tr:nth-child(even) td { background: #f4f8fc; }
  code { background: #eef3fa; color: #0e2841; }
  pre { background: #eef3fa; font-size: 20px; line-height: 1.5; border: 1.5px solid #156082; border-radius: 8px; }
  .src {
    font-size: 15px; color: #666666; margin-top: 18px;
    border-left: 3.5px solid #156082; padding-left: 9px; line-height: 1.5;
  }
  .big { font-size: 31px; font-weight: 800; text-align: center; }
  .point {
    background: #f7f0dc; color: #6e5f1e; font-weight: 700;
    padding: 13px 20px 13px 16px; margin-top: 18px;
    border-left: 6px solid #c9a227; border-radius: 0 10px 10px 0;
  }
  .flow { display: flex; align-items: stretch; gap: 10px; margin: 18px 0; }
  .box {
    flex: 1; border: 2px solid #156082; background: #eaf2fa; color: #0e2841;
    font-weight: 700; text-align: center; padding: 13px 8px; font-size: 22px;
    border-radius: 10px; box-shadow: 0 1.5px 4px rgba(14,40,65,0.13);
  }
  .box.dark { background: linear-gradient(135deg, #0e2841, #156082); border-color: #0e2841; color: #ffffff; }
  .arrow { align-self: center; color: #156082; font-size: 26px; font-weight: 800; }
  .cols { display: flex; gap: 22px; }
  .col { flex: 1; }
  .col h3 { font-size: 24px; font-weight: 800; text-align: center; margin: 4px 0 12px 0; }
  .lane { display: flex; align-items: stretch; gap: 9px; margin: 19px 0; }
  .tag {
    flex: 0 0 96px; display: flex; align-items: center; justify-content: center;
    background: #0e2841; color: #ffffff; font-size: 18px; font-weight: 800;
    border-radius: 8px; letter-spacing: 1px; text-align: center;
  }
  .tag.llm { background: #156082; }
  .tag.env { background: #5b7a8c; }
  .lane .box { font-size: 21px; padding: 13px 6px; }
  .num {
    display: inline-flex; align-items: center; justify-content: center;
    width: 25px; height: 25px; border-radius: 50%;
    background: #0f9ed5; color: #ffffff; font-size: 16px; font-weight: 800;
    margin-right: 6px; vertical-align: 2px;
  }
  .box.dark .num { background: #ffd166; color: #0e2841; }
  .discard {
    flex: 1; border: 2px dashed #9aa7b4; background: #f4f6f8; color: #66707c;
    font-weight: 700; text-align: center; padding: 13px 6px; font-size: 21px; border-radius: 10px;
  }
  .loop {
    margin-top: 20px; background: #eef6fb; border: 1.5px solid #b9d6ea; border-radius: 10px;
    color: #0e4da4; font-weight: 800; font-size: 21px; text-align: center; padding: 9px 10px;
  }
  section.title {
    background-size: cover;
    background-image: linear-gradient(125deg, #0e2841 0%, #123f6e 34%, #156082 58%, #0f9ed5 82%, #7cc4e8 100%);
    color: #ffffff; text-align: center; padding-top: 170px;
  }
  section.title h1 { color: #ffffff; font-size: 46px; text-align: center; }
  section.title h2 { color: #eaf6ff; font-size: 28px; text-align: center; }
  section.title h2::after { display: none; }
  section.title strong { color: #ffd166; }
  section.title header, section.title footer { display: none; }
  section.divider {
    background-size: cover;
    background-image: linear-gradient(125deg, #0e2841 0%, #156082 60%, #0f9ed5 100%);
    color: #ffffff; padding-top: 250px;
  }
  section.divider h1 { color: #ffffff; font-size: 44px; text-align: left; }
  section.divider header, section.divider footer { display: none; }
---

<!-- _class: title -->
<!-- _header: "" -->
<!-- _footer: "" -->
<!-- _paginate: false -->

# DLC26 後期 BERT
## 自然言語処理を学んでみよう

〜 BERTで、文章の目的を判断するAIを作ってみる 〜

**4カ月プランたたき台**

※ すり合わせ前の案です。未決定の項目は未決定として示しています。

---

<!-- _header: "目的" -->
<!-- _footer: "ゴールは「全員が学習を完走し、結果を説明できる」こと" -->

## 文章の目的を判断する試作を作る

文章の「目的」をBERTが判断し、**結果・確信度・案内**をチャット形式で表示する。

- 全員が自分の実験Branchで学習を**1回以上完走**し、結果を説明できる
- 学習データ **800〜2,000件**規模を自分たちで作る
- **Macro F1**・混同行列・誤分類例で評価できる
- 最終回で個人最終まとめを発表する

---

<!-- _header: "目的" -->
<!-- _footer: "BERT単体は分類まで。回答は生成しない" -->

## やること・やらないこと

| やること | やらないこと |
|---|---|
| 事前学習済みBERTのファインチューニング | BERTをゼロから事前学習 |
| 文章の目的を分類する | 回答文を生成する |
| 定型の案内文・資料リンクを表示 | 対話の文脈保持・外部検索連携 |
| 自分たちで日本語データを作る | 既存ベンチマークを題材にする |

<div class="point">FAQ Bot・ナレッジ検索などへの発展は、今回のスコープ外。まず分類を確実に動かす。</div>

---

<!-- _class: divider -->
<!-- _header: "" -->
<!-- _footer: "" -->

# 4カ月の進め方

---

<!-- _header: "全体像" -->
<!-- _footer: "4カ月×前半／後半＝全8回。前期の型をそのまま使う" -->

## 全体像：知る → データ → 学習 → 試す

| 月 | STEP | 前半 | 後半 |
|---|---|---|---|
| 1カ月目 | STEP 1 知る | BERTと文章分類、カテゴリ案 | Tokenizer、種データを書く |
| 2カ月目 | STEP 2 データ | データ設計と生成の方法 | データセットv1とテスト固定 |
| 3カ月目 | STEP 3 学習・評価 | 共通環境とBaseline学習 | 実験結果の比較 |
| 4カ月目 | STEP 4 試す | チャット試作と誤分類分析 | 個人最終まとめと総括 |

各回 **19:00〜20:00** の60分ワークショップ＋KPT

---

<!-- _header: "全体像" -->
<!-- _footer: "Baseline固定・変更点は1つずつ・失敗も共有" -->

## 実験の流れは前期の型を踏襲する

<div class="flow">
<div class="box">VS Codeで<br>書く</div>
<div class="arrow">→</div>
<div class="box">実験Branchへ<br>Push</div>
<div class="arrow">→</div>
<div class="box dark">Kaggleで<br>学習</div>
<div class="arrow">→</div>
<div class="box">ローカルで<br>共通評価</div>
<div class="arrow">→</div>
<div class="box"><code>results</code> に<br>記録</div>
</div>

- 新しく覚える運用は増やさない。変えるのは**題材とデータ**
- リポジトリは原則**1本**（練習用／本番用の取り違え防止）

---

<!-- _header: "1カ月目" -->
<!-- _footer: "カテゴリは、実際に分けてみてから決める" -->

## STEP 1：自然言語処理を知る

**第1回（前半）BERTと文章分類を知る**

- Tokenizer／双方向の文脈理解／特徴抽出の全体像
- 聞かれそうな質問を持ち寄り、実際に分けてみる
- カテゴリ候補：操作方法／内容／困りごと／その他

**第2回（後半）Tokenizerを触る、種データを書く**

- トークン化の結果を目で確認する
- 種データを20〜30件書き、迷った文を全員で裁定する

---

<!-- _header: "2カ月目" -->
<!-- _footer: "テストは固定し、以後は学習に使わない" -->

## STEP 2：データを考える

**第3回（前半）データ設計と生成の方法**

- 生成AIで増やしてみた結果を持ち寄る
- 生成プロンプトと品質チェックの方法を決める

**第4回（後半）データセットv1とテストの固定**

- 件数・分布・重複を集計してレビューする
- **ゴールデンテスト**を固定し、データカードを作成する
- ラベル付けガイド（定義・例・反例・優先順位）を改訂する

---

<!-- _header: "3カ月目" -->
<!-- _footer: "数値と誤分類例と仮説を、セットで共有する" -->

## STEP 3：Kaggleで学習・評価

**第5回（前半）共通環境とBaseline学習**

- 全員がBaselineを1回完走する
- Macro F1・混同行列・誤分類例の読み方をそろえる
- 各自が試す**変更点1つ**を宣言する

**第6回（後半）実験結果の比較**

- 良くなったか悪くなったかを、数値と誤分類例の両方で示す
- データ側の改善とモデル側の改善を分けて整理する

---

<!-- _header: "4カ月目" -->
<!-- _footer: "精度を競う場ではなく、考え方を説明する場" -->

## STEP 4：チャット形式で試す

**第7回（前半）チャット試作と誤分類分析**

- 実際に文を入れて試し、誤判定を集める
- 確信度しきい値と聞き返しの設計を決める
- 案内文と資料リンクを確定する

**第8回（後半）個人最終まとめと総括**

- 目指した分類・試した施策・結果の解釈・学びを発表する

---

<!-- _class: divider -->
<!-- _header: "" -->
<!-- _footer: "" -->

# データと評価

---

<!-- _header: "データ作成" -->
<!-- _footer: "生成AIだけで作らない。種とテストは人間が書く" -->

## データ作成は3層構成

<div class="flow">
<div class="box">種データ<br>人間が書く</div>
<div class="arrow">→</div>
<div class="box dark">拡張データ<br>生成AIで増やす</div>
<div class="arrow">→</div>
<div class="box">学習<br>800〜2,000件</div>
</div>

<div class="flow">
<div class="box">ゴールデンテスト<br>人間だけが書く</div>
<div class="arrow">→</div>
<div class="box">評価専用<br>100〜200件</div>
<div class="arrow">→</div>
<div class="discard">学習には<br>使わない</div>
</div>

- 拡張は言い回し・長さ・誤字・主語省略を変える
- 分割は生成バッチや元テーマ単位。ランダム分割だけに頼らない

---

<!-- _header: "データ作成" -->
<!-- _footer: "「その他」の扱いは未決定。第1回で分けてから決める" -->

## 「その他」は比較して決める

| 案 | 内容 | 注意点 |
|---|---|---|
| A：4分類 | 「その他の目的」も学習する | <span class="red">ゴミ箱化</span>のリスク |
| B：3分類＋フォールバック | 確信度が低い文は聞き返しに回す | 試作側の設計が必要 |

- 人間が迷う文は、モデルにも難しい
- どちらでも**ラベル付けガイド**が必須（定義・例・反例・優先順位）

---

<!-- _header: "評価" -->
<!-- _footer: "主指標はMacro F1。誤分類例そのものを必ず見る" -->

## 評価の考え方

- **主指標：Macro F1**
  カテゴリごとのF1の平均。件数の多いカテゴリに引っ張られない
- 併記：Accuracy、カテゴリ別Precision／Recall、混同行列
- 必ず見る：**誤分類例そのもの**
  数値が良くても、中身が悪化していないか確認する
- 確信度は正しさの保証ではない
  「確信度が高いのに間違っている」例を集める

<div class="point">しきい値は検証データで決め、テストで調整しない。</div>

---

<!-- _header: "チャット試作" -->
<!-- _footer: "確信度が低いときは断定せず、聞き返す" -->

## チャット試作の範囲

<div class="flow">
<div class="box">文章を<br>入力</div>
<div class="arrow">→</div>
<div class="box dark">BERTが<br>目的を判断</div>
<div class="arrow">→</div>
<div class="box">カテゴリ＋<br>確信度を表示</div>
<div class="arrow">→</div>
<div class="box">定型の案内文／<br>資料リンク</div>
</div>

- 確信度がしきい値未満：断定せず聞き返し・候補提示
- まず**CLI**で動く最小構成。画面形式は任意の追加
- 案内文と資料リンクはカテゴリごとに用意する

---

<!-- _header: "運営" -->
<!-- _footer: "運営準備を小林に集中させない" -->

## 運営の工夫（前期の教訓を反映）

- 60分で終わるよう、タイムテーブルと「**議論の軸・問い**」を事前共有
- 資料は事前共有し、当日は差分と質疑に絞る
- 準備タスクを「必須」と「できたら嬉しい」に分ける
- 役割分担を最初に決める：進行／資料／環境／データ／記録
- 事前課題は1回あたり**60〜120分以内**
- KPTは冒頭の個人記入時間を維持する

---

<!-- _header: "リスク" -->
<!-- _footer: "一番のリスクは、生成文のクセを覚えること" -->

## リスクと対策

| リスク | 対策 |
|---|---|
| 生成文のクセを覚える | 種データを核にし、テストは人間の文だけ |
| カテゴリ境界が曖昧 | ラベル付けガイドと境界例の裁定 |
| 学習とテストの漏れ | バッチ単位の分割、テストを生成の種にしない |
| 環境構築で詰まる | トークナイザ依存を早期に検証、少量データで一巡確認 |
| 期待値のずれ | 「分類まで、回答は生成しない」を最初に明記 |
| 参加者の負担過多 | 課題量を抑え、途中経過も共有対象にする |

---

<!-- _header: "すり合わせ" -->
<!-- _footer: "未決定の項目は、ここで一緒に決める" -->

## すり合わせで決めること（1／2）

1. **開始月**と開催曜日・時刻
2. カテゴリを**3つ**にするか**4つ**にするか
3. 参加者数と役割分担
4. データ作成の担当範囲、生成AIの利用範囲

<div class="point">特に2は、第1回で実際に文を分けてみてから決める想定。</div>

---

<!-- _header: "すり合わせ" -->
<!-- _footer: "数字の約束は、データの難しさが見えてから" -->

## すり合わせで決めること（2／2）

5. リポジトリ名と公開／非公開
6. チャット試作の形態（CLIのみか、画面まで作るか）
7. 定量ゴールの確定時期
8. 使用モデルの確定（日本語BERTを既定とする案）

<div class="point">定量ゴールは、3カ月目の開始時に決める案を置いている。</div>

---

<!-- _header: "まとめ" -->
<!-- _footer: "" -->
<!-- _paginate: false -->

## 締め

<div class="big">データを自分たちで作ること自体が、<br>今回の学びの中心</div>

- 前期で身につけた型はそのまま使える
- 新しいのは「題材」と「データの作り方」

**まずは、すり合わせで決めることから一緒に決めましょう。**
