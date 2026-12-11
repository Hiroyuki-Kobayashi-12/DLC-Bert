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

# DLC26 後期｜自然言語処理を学んでみよう

## BERTで、文章の目的を判断するAIを作ってみる

約4カ月・2週間に1回・全8回を目安に

詳細は、参加者と相談しながら決めていきます

---

<!-- _header: "目指すもの" -->
<!-- _footer: "文章の「何をしたいか」を判断する、小さなAIを作ります" -->

## 目指すもの：文章の目的を判断するAI

普段の会話のように文章を入力すると、その文章が「**何をしたいのか**」をBERTが判断します。

- 「使い方を教えてほしい」
- 「この言葉の意味を知りたい」
- 「エラーが出て困っている」

といった文章を、どのような目的の質問なのか**分類**するイメージです。

<div class="point">分類カテゴリは最初から決めず、実際に触ってからみんなで考えます。</div>

---

<!-- _header: "目指すもの" -->
<!-- _footer: "回答文を生成するのではなく、分類の仕組みを自分たちで学びます" -->

## チャット試作のイメージ

<div class="flow">
<div class="box">文章を入力</div>
<div class="arrow">→</div>
<div class="box dark">BERTが分類</div>
<div class="arrow">→</div>
<div class="box">予測した目的<br>＋確信度</div>
<div class="arrow">→</div>
<div class="box">必要に応じて<br>簡単な案内</div>
</div>

- **確信度**：モデルがどれくらい自信を持って判断したかの目安です
- ブラウザで開けるシンプルな画面（入力欄＋結果表示）を想定しています
- ChatGPTのように回答文を自由に生成するものではありません

<div class="point">中心になるのは、文章を分類する仕組みを自分たちで学習・評価することです。</div>

---

<!-- _header: "大切にしたい進め方" -->
<!-- _footer: "前期の顔検出で経験した流れを、そのまま引き継ぎます" -->

## 大切にしたい進め方

<div class="flow">
<div class="box">調べる</div>
<div class="arrow">→</div>
<div class="box dark">実際に動かす</div>
<div class="arrow">→</div>
<div class="box">結果を評価する</div>
<div class="arrow">→</div>
<div class="box">改善を試す</div>
<div class="arrow">→</div>
<div class="box">みんなで話し合う</div>
</div>

- **まず<span class="red">触ってみる</span>**：最初の1カ月で、少量データの学習・推論を体験します
- **疑問を持ち寄る**：調べたことや分からなかったことを話し合います
- **結果を比べる**：数字だけでなく、どんな文章を間違えたかも確認します
- **失敗も成果にする**：うまく動かなかったことや途中経過も共有します

---

<!-- _class: divider -->

# 全体スケジュール

---

<!-- _header: "全体スケジュール" -->
<!-- _footer: "約2週間に1回・1回60分＋KPT、全8回が目安です" -->

## 全体スケジュール（全8回）

| 時期 | 回 | テーマ | その回で目指すこと |
|---|---|---|---|
| **1カ月目** | 第1回 | BERTと文章分類を知る | 完成イメージを見て、何を分類したいか考える |
| | 第2回 | 小さく動かしてみる | 少量のサンプルデータで学習・推論を体験する |
| **2カ月目** | 第3回 | 文章データを考える | 分類カテゴリと、正解ラベルの付け方を話し合う |
| | 第4回 | データを作ってみる | 自分たちの文章と生成AIを使い、学習データを増やす |
| **3カ月目** | 第5回 | 学習・評価を進める | 共通データでBaselineを作り、評価の見方をそろえる |
| | 第6回 | 改善を試してみる | 条件を1つ変え、結果と誤分類を比較する |
| **4カ月目** | 第7回 | チャット形式で試す | 自分たちのモデルへ文章を入力し、分類結果を確認する |
| | 第8回 | 成果と学びを共有する | 取り組み・工夫・結果・学びを振り返る |

---

<!-- _header: "全体スケジュール" -->
<!-- _footer: "進み具合に応じて、内容や順番は柔軟に調整します" -->

## 進め方のリズム

<div class="flow">
<div class="box">事前に少し試す</div>
<div class="arrow">→</div>
<div class="box dark">会議で共有・<br>ディスカッション</div>
<div class="arrow">→</div>
<div class="box">次につなげる</div>
</div>

- 開催は**約2週間に1回、1回60分＋KPT**を想定しています
  - KPT：終わったあとに、良かったこと・課題・次に試すことを振り返る時間です
- 開始日や開催曜日は、参加者の予定を見ながら決めます
- 最初からすべてを決める必要はありません

<div class="point">実際にBERTを触り、参加者の意見を聞きながら具体化していきます。</div>

---

<!-- _header: "1カ月目" -->
<!-- _footer: "精度は求めず、「分類結果が返ってくる体験」を大切にします" -->

## 1カ月目｜まずBERTを知って、動かしてみる

**第1回：BERTと文章分類を知る**

- 運営側が用意した簡単なチャット試作のデモを見ます
- 「文章を入力すると目的を分類する」完成イメージを共有します

**第2回：少量のデータで学習・推論する**

- 運営側が用意した小さなサンプル（30〜60件）を使います
- Kaggleで事前学習済みBERTを**fine-tuning**（自分の課題に合わせて追加で学習させること）します
- **Tokenizer**（文章をモデルが扱える単位に分ける仕組み）も確認します

---

<!-- _header: "2カ月目" -->
<!-- _footer: "「何を正解とするか」を、参加者同士で整理していきます" -->

## 2カ月目｜自分たちでデータを考える

**第3回：分類カテゴリと正解を考える**

- 実際に分類を試した経験をもとに、カテゴリの名前や数を話し合います
- 同じ文章でも人によって分類先が違うことがあります。迷ったときの考え方も整理します

**第4回：データを増やしてみる**

- まず人が考えた自然な質問文を用意し、生成AIで言い換えを増やします
- 不自然な文章や、似た文章が多くなっていないかも確認します
- この頃までに、学習用と評価用のデータを分ける方法も整理します

---

<!-- _header: "3カ月目" -->
<!-- _footer: "評価の見方は共通にして、変える条件はまず1つだけにします" -->

## 3カ月目｜学習して、結果を比べる

**第5回：共通Baselineを作る**

- **Baseline**：改善を比べるための、最初の共通条件での結果です
- Accuracy（全体の正解率）やMacro F1（カテゴリごとのバランスも見る指標）、混同行列（どのカテゴリ同士を間違えたかの表）、誤分類例を見ます

**第6回：改善を試す**

- 学習率、epoch数（学習データを何周させるか）、データの種類など、気になった条件を**まず1つだけ**変更します
- 良くなった理由や、うまくいかなかった理由を考えます

---

<!-- _header: "4カ月目" -->
<!-- _footer: "高い精度よりも、考え方と試行錯誤を説明できることを重視します" -->

## 4カ月目｜使ってみて、学びをまとめる

**第7回：チャット形式で試す**

- 自分たちのモデルへ自由に文章を入力し、予測カテゴリと確信度を確認します
- 必要に応じて、登録済みの案内文や資料リンクを表示します
- 確信度が低い場合や間違えた場合の見せ方も話し合います。画面の作り込みはしなくて大丈夫です

**第8回：個人最終まとめ**

- 目指した分類、試したこと、結果、難しかったこと、得られた学びを共有します

---

<!-- _header: "データ" -->
<!-- _footer: "件数は仮の目安です。負担を見ながら調整します" -->

## データは少しずつ増やす

最初から大量の文章を用意する必要はありません。

<div class="flow">
<div class="box">お試し<br>30〜60件</div>
<div class="arrow">→</div>
<div class="box dark">最初のBaseline<br>200〜400件</div>
<div class="arrow">→</div>
<div class="box">改善実験<br>800件程度〜</div>
</div>

- お試し：学習から推論まで動かしてみる
- 最初のBaseline：自分たちのデータで評価を始める
- 改善実験：データの量や多様性による違いを調べる

<div class="point">少量では結果が安定しないこともありますが、それも学びの一つとして扱います。</div>

---

<!-- _header: "データ" -->
<!-- _footer: "最終テスト用データは、モデルや設定を決めるためには使いません" -->

## データの3つの種類

<div class="cols">
<div class="col"><h3>種データ</h3>

- 参加者が自分で考えた質問・相談文
- 実際に聞かれそうな自然な文章が土台です
</div>
<div class="col"><h3>拡張データ</h3>

- 生成AIで言い回しを増やした文章
- 言い換えのバリエーションを広げます
</div>
<div class="col"><h3>最終テスト用データ</h3>

- 学習や改善には使わず、最後に性能を確かめる文章
- 学習用と似た文章が混ざらないようにします
</div>
</div>

<div class="point">最終テスト用データの件数は、データが整ってから決めます。</div>

---

<!-- _header: "開発環境と記録" -->
<!-- _footer: "前期の顔検出で使った流れを、できるだけ再利用します" -->

## 開発環境と記録の残し方

<div class="flow">
<div class="box">VS Codeで編集</div>
<div class="arrow">→</div>
<div class="box">GitHubの<br>個人Branch</div>
<div class="arrow">→</div>
<div class="box dark">Kaggleで学習</div>
<div class="arrow">→</div>
<div class="box">評価・考察</div>
<div class="arrow">→</div>
<div class="box">GitHubへ記録</div>
</div>

- GitHubをコードと記録の正本とし、Kaggleを主な学習場所にします。データもGitHubにCSVで置きます
- リポジトリは原則1本とし、練習用と本番用を取り違えにくくします
- 設定・結果・誤分類例・考察を記録し、後から再現できるようにします

---

<!-- _header: "開発環境と記録" -->
<!-- _footer: "動作確認を先に行い、詰まりやすい所を早めに見つけます" -->

## モデルと事前の動作確認

- 日本語BERTの候補として `tohoku-nlp/bert-base-japanese-v3` を想定しています
- 使用するモデルは、Kaggleでの動作確認を踏まえて決めます
- モデルやTokenizerの依存関係（動くために必要な部品）は、運営側で少量データによる動作確認を先に行います
- サンプルデータは運営側で事前に用意し、カテゴリは仮置きから始めます

<div class="point">参加者が最初に触る段階で、環境の詰まりに時間を使わない形を目指します。</div>

---

<!-- _header: "無理なく続けるために" -->
<!-- _footer: "業務と両立できる範囲で、必要なことを優先します" -->

## 無理なく続けるために

- 事前課題は**1回あたり60〜120分以内**を目安にします。難しい場合は途中経過だけでも共有できます
- 会議では、全員が同じ内容を長く発表するのではなく、違い・疑問・試したことを中心に話します
- タイムテーブルと「今回話し合いたい問い」を事前に共有します
- 運営タスクは「必要なこと」と「余裕があれば」に分け、直前に作業を増やし過ぎないようにします
- 進行、資料、環境、データ、記録の役割を分担し、特定の人に準備が集中しないようにします
- 毎回のKPTで、参加者が取り組みやすかったかも振り返ります

---

<!-- _header: "始める前に" -->
<!-- _footer: "最初からすべてを決める必要はありません" -->

## 始める前にみんなで決めたいこと

- 開始時期と開催曜日
- 参加人数と運営の役割分担
- 文章の分類カテゴリと、その使い道
- 参加者が作るデータの範囲と、生成AIの使い方
- GitHubリポジトリと資料の公開範囲
- チャット試作をどこまで画面化するか

<div class="point">実際にBERTを触り、参加者の意見を聞きながら具体化していきます。</div>

---

<!-- _header: "まとめ" -->
<!-- _footer: "" -->

## まとめ

<div class="big">今回のゴールは、立派なチャットBotを<br>完成させることだけではありません</div>

- 自然言語処理を自分たちで**調べ、動かし、評価し、改善する**
- その経験を、次の技術や実務にも活かせる形で残していきたいと考えています
- まずはデモを見て、小さく動かすところから始めましょう
