---
marp: true
theme: default
paginate: true
size: 16:9
header: "DLC26 後期"
footer: ""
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

# DLC26 後期 BERT

## 現状の説明 〜 どこまで決まって、次に何をするか 〜

自然言語処理を学んでみよう

2026年12月時点

---

<!-- _header: "目的" -->
<!-- _footer: "文章の目的を判断する、小さなAIを自分たちで作る" -->

## 後期BERTの目的

普段の会話のように文章を入力すると、その文章が**何をしたいのか**をBERTが判断する試作を目指します。

- 例：「使い方を教えてほしい」「この言葉の意味を知りたい」「エラーが出て困っている」
- 分類カテゴリは最初から決めず、**触ってからみんなで考える**
- 回答文を生成するのではなく、**分類の仕組みを学習・評価する**ことが中心

<div class="point">最終形は、予測した目的と確信度を表示し、必要に応じて簡単な案内を返すチャット試作です。</div>

---

<!-- _header: "全体の流れ" -->
<!-- _footer: "1カ月目から手を動かし、少しずつ深める4カ月" -->

## 4カ月プランの流れ

| 時期 | テーマ | 目指すこと |
|---|---|---|
| 1カ月目 | 知って、動かしてみる | デモを見て、少量データで学習・推論を体験 |
| 2カ月目 | データを考える | カテゴリと正解の付け方を話し合い、データを増やす |
| 3カ月目 | 学習して比べる | 共通Baselineを作り、条件を1つ変えて比較 |
| 4カ月目 | 使って、まとめる | チャット形式で試し、学びを共有 |

- 約2週間に1回・全8回、1回60分＋KPTを想定
- 進み具合に応じて内容や順番は**柔軟に調整**します

---

<!-- _header: "決まったこと" -->
<!-- _footer: "土台の決めごとはそろった。あとは段階0から作る" -->

## 決まったこと（土台）

- モデルは**東北大BERT 1種類**。モデル構造をみんなが見られるようにする
- まず**段階0**：デモと少量サンプル（30〜60件）で完成イメージをつかむ
- サンプルは運営が事前に用意し、カテゴリは仮置き
- データは**GitHubにCSV**で置き、リポジトリと資料は**公開**で進める
- 評価の見方は共通にし、改善は**条件を1つ変えて**比べる
- 各回の資料と最終まとめは**Marp**で作る。人数は固定しない

---

<!-- _header: "決まったこと" -->
<!-- _footer: "分類が中心。最終テストは学習に使わず、最後の確認だけ" -->

## 決まったこと（進め方）

<div class="flow">
<div class="box">文章を入力</div>
<div class="arrow">→</div>
<div class="box dark">BERTが分類</div>
<div class="arrow">→</div>
<div class="box">予測と確信度</div>
<div class="arrow">→</div>
<div class="box">案内を表示</div>
</div>

- チャット試作は**ブラウザで開けるシンプルな画面**（入力欄＋結果表示）
- データは少しずつ増やす：30〜60件 → 200〜400件 → 800件程度
- 最終テスト用データは学習に使わず、**ローカルの評価だけ**で使う
- 精度が出なかったときの考察も**成果として扱う**と宣言する

---

<!-- _header: "勉強内容" -->
<!-- _footer: "テーマは「説明できること」を軸に置く" -->

## 勉強内容のテーマ

終了時に**自分の言葉で説明できること**のリストを、ワークショップのテーマとして置きます。

- BERTが文章をどう読むか（図と直感＋[CLS]と分類ヘッドまで）
- fine-tuningで何が変わるか
- なぜ評価データを分けるか
- 誤分類をどう読むか

<div class="point">このリストは最終まとめの見方にもなり、他のテーマでも活かせる形にします。</div>

---

<!-- _header: "勉強内容" -->
<!-- _footer: "Tokenizerとデータセットも、立派なテーマとして扱う" -->

## テーマ：Tokenizerとデータセット

<div class="cols">
<div class="col"><h3>Tokenizer</h3>

- 分かち書き＋WordPieceの2段構え
- 未知語や、長すぎる文の切り捨て
- 第2回で実際に目で見て確認
</div>
<div class="col"><h3>データセットについて</h3>

- 種データ・拡張データ・最終テストの違い
- 生成AIデータの偏りとリークの防ぎ方
- 同じ文を各自でラベル付けし、割れる所を見る
</div>
</div>

カテゴリの曖昧さは**単一ラベル＋優先順位ルール**で扱い、迷った例は話し合いの材料にします。

---

<!-- _header: "勉強内容" -->
<!-- _footer: "bestの選び方も、答えを決めずに教材として話し合う" -->

## テーマ：評価とbest判定

- 評価は Accuracy／Macro F1／混同行列／**誤分類例**で見る
- bestの判定は、Validation Loss最小かMacro F1最大かを**教材として扱う**
- 両方を毎エポック記録し、設定で切り替えられる形にする
- 確信度の読み方は、余裕があればディスカッションのテーマに

<div class="point">数字だけでなく「どんな文章を間違えたか」を見ることを大切にします。</div>

---

<!-- _header: "環境と記録" -->
<!-- _footer: "前期の型を踏襲し、人数が増えても衝突しにくい形" -->

## 環境と記録の流れ

<div class="flow">
<div class="box">VS Codeで編集</div>
<div class="arrow">→</div>
<div class="box">自分のBranchへPush</div>
<div class="arrow">→</div>
<div class="box dark">Kaggleで学習</div>
<div class="arrow">→</div>
<div class="box">ローカルで評価</div>
<div class="arrow">→</div>
<div class="box">記録を残す</div>
</div>

- 実験Branchは `sandbox/<GitHubユーザー名>`、記録は `results/<GitHubユーザー名>/`
- Kaggleでは `kaggle.ipynb` から `kaggle_line/` を**ファイル名順に実行**
- 失敗や途中経過も共有する。置いていかない仕組みはできる範囲で

---

<!-- _header: "設計の方針" -->
<!-- _footer: "読みやすく、後から直しやすい形を大切にする" -->

## 設計の方針

- 設定は**1か所に集約**し、条件変更はそこだけを編集
- ファイルの分け方は固定せず、読みやすさと保守しやすさで提案を受ける
- 各ファイルの冒頭に「役割・受け取るもの・渡すもの」を書く
- モデル構造と、凍結／学習対象の内訳を**見える形**にする
- 凍結設定で、ヘッドだけ学習から全体学習まで選べる

<div class="point">前期のコードは枠組みの参考。BERTに合わせて新規に考えます。</div>

---

<!-- _header: "未決定・仮置き" -->
<!-- _footer: "決まっていない所は、触りながらみんなで決める" -->

## 未決定・仮置き

| 項目 | 状態 |
|---|---|
| 開始時期・開催曜日 | 未決定 |
| カテゴリの最終決定 | 仮置き4つで触ってから第3回で決める |
| seedの運用 | 仮置き（Baselineは固定、改善実験では変更も選べる） |
| best判定の基準 | 教材として3カ月目に話し合う |
| 再現性の伝え方 | 今後決める |
| 事前課題の量 | 仮置き（60〜120分目安） |

---

<!-- _header: "次のステップ" -->
<!-- _footer: "次は段階0。デモが見せられる状態を作る" -->

## 次のステップ

<div class="flow">
<div class="box dark">段階0を渡す</div>
<div class="arrow">→</div>
<div class="box">Tokenizer動作確認</div>
<div class="arrow">→</div>
<div class="box">サンプル30〜60件</div>
<div class="arrow">→</div>
<div class="box">チャット試作デモ</div>
</div>

- 設計書をもとに、環境づくりの**段階0だけ**を進める
- 受け取りでは、動作確認の結果と仮置き・質問の一覧を確認
- その先は、開始時期を相談しながら第1回へつなげる

---

<!-- _class: divider -->

# まとめ

---

<!-- _header: "まとめ" -->
<!-- _footer: "" -->

## まとめ

<div class="big">決まった土台の上で、触りながら決めていく</div>

- 目的と4カ月の流れ、土台の決めごとはそろった
- 勉強内容は「説明できること」を軸に、テーマとして置いた
- 未決定の所は仮置きと明示し、みんなで決める
- 次は段階0で、デモが見せられる状態を作る
