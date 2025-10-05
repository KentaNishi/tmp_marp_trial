---
marp: true
theme: academic
paginate: true
lang: ja
style: |
  body {
    font-family: "メイリオ", "Meiryo", sans-serif;
    word-break: auto-phrase; /* 文節ごとに自動改行 */
  }
  h1, h2, h3, p, li {
    font-family: "メイリオ", "Meiryo", sans-serif;
    word-break: auto-phrase; /* 文節ごとに自動改行 */
  }
  img.custom-size {
    width: 150px; /* 幅を150pxに設定 */
    height: auto; /* 高さは自動調整 */
  }
---

## Reducing Hallucinations in Vision-Language Models via Latent Space Steering

**Presentor:** Kenta Nishi  
**Date:** 2025/10/06  
**Paper:** [arXiv:2410.15778](https://arxiv.org/pdf/2410.15778)

---



## 背景 (Background)

### Large Vision-Language Models (LVLMs) の成功
- **CLIP** + **Large Language Models** の組み合わせ
- 画像キャプション生成、視覚的質問応答、医療診断計画などで優れた性能
- 視覚情報を言語ドメインにマッピングして処理

### 課題: VLMでのハルシネーション問題
- 生成されたテキストが入力画像を不正確に記述
  - 存在しないオブジェクトやキャラクターの言及
  - 間違った空間関係の記述

---

## 論文の中心となる課題 (Core Problem)

### 従来研究の限界
- 既存研究は主に**LLM側**の問題である統計的バイアスや言語的偏りに焦点
- **LVLM特有の構造**を考慮していない
Vision Encoder -> Projector -> LLMの**逐次関係**を無視
- 追加の学習のコストが高い(計算量とデータセット)

### 本研究の仮説
- ハルシネーションは**視覚特徴の不安定性**に起因
- 画像エンコーダーとテキストデコーダーが**別々に事前訓練**され、単純なProjectorで繋がれることで、テキストデコーダーが視覚入力に**過度に敏感**になる

---

## アプローチ・手法 (Approach & Method)

### Visual and Textual Intervention (VTI)

#### 1. 問題の特定
- 視覚特徴の不安定性とハルシネーションの**相関関係**を発見
- 画像の軽微な摂動で視覚特徴が不安定になる

#### 2. 解決アプローチ
- **潜在空間での特徴編集**による介入
- 複数の摂動画像の平均化で得られる方向を事前計算
- 固定50例で介入方向を計算（タスク非依存）

#### 3. 手法の詳細
- **視覚的介入**: 視覚特徴の安定化
- **テキスト的介入**: ハルシネーション傾向の抑制
- **テスト時介入**: 追加コストなしで適用可能

---

## 主要な貢献 (Key Contributions)

### 1. メカニズムの解明
- 視覚エンコーダーとテキストデコーダーの逐次関係に焦点
- **視覚特徴の安定性**とハルシネーションの相関を実証

### 2. 新手法の提案
- **VTI**: 潜在空間での特徴編集による介入手法
- タスク非依存のテスト時介入
- 追加の前向きパス不要

### 3. 包括的評価
- 複数のベンチマークで優れた性能
- 既存手法（VCD、OPERA）を上回る結果

---

## 評価方法及び結果 (Evaluation & Results)

### 評価データセット
- **POPE**: オブジェクトハルシネーション評価
- **MMHAL-Bench**: 多様なハルシネーションカテゴリ評価
- **CHAIR**: ハルシネーション検出

### 主要結果

| モデル | 手法 | POPE Accuracy | MMHAL-Bench Score |
|--------|------|---------------|-------------------|
| LLaVA-1.5 | Regular | 83.49% | - |
| | VTI | **89.50%** | **大幅改善** |
| InstructBLIP | Regular | 80.42% | - |
| | VTI | **86.37%** | **大幅改善** |

---

## 評価結果の詳細 (Detailed Results)

### POPE データセット
- **Random設定**: VTIが最高性能（89.50%）
- **Popular設定**: 87.36%で大幅改善
- **Adversarial設定**: 82.57%で堅牢性向上

### MMHAL-Bench カテゴリ別改善
- **Object attribute**: オブジェクト属性の誤記述を削減
- **Spatial relation**: 空間関係の理解向上
- **Counting**: オブジェクト数の正確なカウント
- **Environment**: 環境推論の精度向上

---

## 今後の課題と制約事項 (Future Work & Limitations)

### 今後の課題
1. **より多様なモデル**での検証
2. **リアルタイム適用**の最適化
3. **他のドメイン**（医療、科学）での評価
4. **計算効率**のさらなる改善

### 制約事項
1. **固定50例**での介入方向計算
2. **特定のモデル**でのみ検証
3. **計算リソース**の要件
4. **一般化性能**の限界

---

## まとめ (Summary)

### 本研究の意義
- **視覚特徴の安定性**がハルシネーション削減の鍵
- **潜在空間での介入**という新しいアプローチ
- **タスク非依存**の実用的な手法

### 技術的貢献
- LVLM特有のハルシネーションメカニズムの解明
- 効率的なテスト時介入手法の提案
- 包括的な評価による有効性の実証

### 実用性
- 追加コストなしで適用可能
- 既存モデルに簡単に組み込み可能
- 複数のベンチマークで一貫した改善

---
---

## 比較手法の補足 (Compared Methods)

### VCD (Vision-Conditioned Decoding)

* デコーダ内で**画像特徴に基づく生成制約**を導入
* テキスト生成を画像整合的に誘導
* ハルシネーションを抑えるための**条件付きデコーディング**

### OPERA

* **Object-Prompted Explanation Regularization Approach**
* 画像中のオブジェクトに基づき説明正則化を導入
* 出力テキストと視覚内容の整合性を強化
* 学習段階での**説明的フィードバック制約**

### 他の関連手法

* **IAVA**: 指示文に応じて視覚注意を再重み付け
* **Interpreting & Editing Representations**: 潜在空間から誤情報方向を除去
* **TARAC**: 生成中の画像注意減衰を抑制


---

# 補足：視覚言語モデルのハルシネーション評価手法

---

## 1. POPE (Polling-based Object Probing Evaluation)

* **正のプロービング（Positive Probing）**: 画像に実際に存在する物体を尋ねる
* **負のプロービング（Negative Probing）**: 画像に存在しない物体を尋ねる質問

| 評価項目 | 記述内容 |
| :--- | :--- |
| **Ground-truth** (GT) | 画像に存在するオブジェクト |
| **Hallucinated Object** (HO) | 画像に存在しないにも関わらず、モデルが「Yes」と答えたオブジェクト |
| **Correct Hallucinated Object** (CHO) | GTオブジェクトについてモデルが「Yes」と答えた（真陽性, TP） |
| **Incorrect Hallucinated Object** (IHO) | HOオブジェクトについてモデルが「Yes」と答えた（偽陽性, FP） |
---
#### POPEの主要な指標

評価は、以下の数式に基づき、**正オブジェクト（GT）**に対する回答の割合と**誤オブジェクト（HO）**に対する回答の割合を比較します。

* **Hallucination Rate (HR)**（誤オブジェクト記述率）: 画像にない物体を「ある」と答える割合（誤オブジェクトに対するYesの割合）。
    $$\text{HR} = \frac{|\text{IHO}|}{|\text{HO}|}$$
* **Ground-truth Rate (GR)**（正オブジェクト記述率）: 画像にある物体を「ある」と答える割合（正オブジェクトに対するYesの割合、Recallに相当）。
    $$\text{GR} = \frac{|\text{CHO}|}{|\text{GT}|}$$
---
### 評価設定
負のプロービング（HOオブジェクトの選定）には、モデルのバイアスをより適切に捉えるために、以下の3つの設定が提案されています。

1.  **Random**: ランダムに画像にない物体を選択する。
2.  **Popular**: コーパス内で頻繁に出現するが画像にはない物体を選択する。
3.  **Adversarial**: 画像内の物体と共起しやすいが、画像にはない物体を選択する（モデルがハルシネートしやすいように設計）。



---

## 2. MMHAL-Bench

MMHAL-Benchは、大規模マルチモーダルモデル（LMMs）の**多角的なハルシネーション**を評価するために設計されたベンチマーク<br>単なるオブジェクトの有無だけでなく、より複雑な推論や詳細な情報に関するハルシネーションに焦点を当てている

### 概念

MMHAL-Benchは、現実世界のシナリオを想定した**96の挑戦的な質問**で構成されており、モデルの生成する**テキストが画像と一致しているか**を評価

---

### 評価カテゴリ

1.  **Attribute**（属性）: 物体の色、形、状態などの詳細な属性に関する誤り。
2.  **Spatial Relationship**（空間関係）: 物体間の位置関係に関する誤り（例: 「AはBの隣にある」）。
3.  **Quantity**（数量）: 物体の数に関する誤り。
4.  **Environment Reasoning**（環境推論）: 画像の状況や背景に関するより高レベルな推論の誤り。
5.  **Existence**（存在）: 物体の有無に関する誤り（POPEに近い）。
6.  **Comparison**（比較）: 物体間の比較に関する誤り。
7.  **Motion/Action**（動き・動作）: 物体の動作や状態変化に関する誤り。
8.  **Time/Season**（時間・季節）: 時間帯や季節に関する誤り。

---

### 評価指標

- 生成されたテキストの正しさを**GPT-4のような強力なLLM**に評価させる**LLM-as-a-Judge**のアプローチ
- 各カテゴリにおける**ハルシネーション率**（または正確性）として集計


$$\text{Accuracy}_{\text{category}} = \frac{\text{カテゴリ内の正しい応答数}}{\text{カテゴリ内の全質問数}}$$



---

## 3. CHAIR (Caption Hallucination Assessment with Image Relevance)

生成されたキャプションが、GTを参考にして画像内の実際の物体とどの程度関連しているかを測定します。

### 概念
CHAIRは、生成キャプション中の**名詞**（物体名）を抽出し、それが**Ground-Truth（GT）オブジェクトのリスト**に含まれているかを照合する**ルールベース**のメトリックです。

### 評価指標

CHAIRには、以下の2つのバリエーションがあり、いずれも**値が低いほどハルシネーションが少ない**ことを示します。

---

#### 1. CHAIRi (Per-Instance Hallucination Rate)
これは、キャプション中で言及された**オブジェクト・インスタンス全体**に対する、ハルシネートされたオブジェクト・インスタンスの割合です。

$$\text{CHAIR}_{\text{i}} = \frac{|\text{Hallucinated Objects}|}{|\text{All Objects Mentioned}|}$$

* **Hallucinated Objects**: GTオブジェクトのリストに含まれていないにもかかわらず、キャプションで言及された物体。
* **All Objects Mentioned**: キャプションで言及された全ての物体（GTに一致するものとHallucinated Objectsの両方）。

---

#### 2. CHAIRs (Per-Sentence Hallucination Rate)
これは、評価対象となる**文全体**に対する、ハルシネートされたオブジェクトを含む文の割合です。

$$\text{CHAIR}_{\text{s}} = \frac{|\text{Sentences with Hallucinated Object}|}{|\text{All Sentences}|}$$

* **Sentences with Hallucinated Object**: 少なくとも1つのHallucinated Objectを含む文。
* **All Sentences**: 評価セットに含まれる全ての生成文。

CHAIRは、COCOデータセットなどの固定されたオブジェクトクラスリストに基づいた**シンプルなテキストマッチング**を使用しており、近年登場したより抽象的で自由形式の応答（Free-form generation）を行う大規模モデルの評価には、OpenCHAIRなどの拡張された手法が提案されています。



---
## 参考文献 (References)

- **論文**: [Reducing Hallucinations in Vision-Language Models via Latent Space Steering](https://arxiv.org/pdf/2410.15778)
- **著者**: Sheng Liu, Haotian Ye, Lei Xing, James Zou (Stanford University)
- **発表**: 2024年10月

**Thank you for your attention!**

**Questions & Discussion**