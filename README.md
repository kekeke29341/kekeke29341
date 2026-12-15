# 中野哲平

公開プロフィールは [kekeke29341.github.io](https://kekeke29341.github.io/) です。経歴の要約、論文、問い合わせ先はそちらが正本です。

業務委託で、生成 AI の実装と講義を受けています。

## 公開しているコード

自分で書いたものです。2014–2017 年の研究コードは、当時の実験の記録として残しています。本番システムとしては保守していません。カルテを扱うリポジトリの中身は、各 README にあるとおり模擬データです。

### Physical AI・ロボティクス

| リポジトリ | 内容 |
|---|---|
| [biospatial-os](https://github.com/kekeke29341/biospatial-os) | RGB-D 知覚とロボット操作のシミュレーション基盤（PyBullet / MuJoCo / Isaac Sim、模倣学習の比較ベンチ、注意ベースの VLA 参照実装、Pub/Sub バスと複数センサー時刻同期、監査ログ、ROS 2 向けインターフェース設計）。公開版 |
| [robot_arms](https://github.com/kekeke29341/robot_arms) | USB ロボットアームの制御（プロトコル、トランスポート差し替え、近似運動学・解析ヤコビアン・DLS IK・軌道計画、JSONL セッション、CLI、テスト） |
| [DQN_surgery_operation](https://github.com/kekeke29341/DQN_surgery_operation) | 離散関節アクションのアーム到達タスクを DQN / Double DQN で学習する参照実装と 3 シード比較ベンチ（NumPy） |

### MLOps・データパイプライン

| リポジトリ | 内容 |
|---|---|
| [Project14MLops](https://github.com/kekeke29341/Project14MLops) | 複数センサーの収集・時刻同期から、S3 / SageMaker 対応の学習・推論までのパイプライン |

### 論文

論文ごとのリポジトリです。論文 PDF（ワークショップ論文 4 本は LaTeX 原稿付き）と、手法を読み解くための参照実装・テストを置いています。参照実装は合成データで動くもので、論文の実験データや数値の再現ではありません。

| リポジトリ | 内容 |
|---|---|
| [paper-oneshot-tumor-heterogeneity](https://github.com/kekeke29341/paper-oneshot-tumor-heterogeneity) | ICML 2017 Workshop「Predicting Cancer Heterogeneity from One-shot Biopsy」（2026 年改訂版） |
| [paper-cancer-heterogeneity-flow](https://github.com/kekeke29341/paper-cancer-heterogeneity-flow) | ICML 2017 Workshop「Visualizing Cancer Heterogeneity with Dynamic Flow」（2026 年改訂版） |
| [paper-brain-metastasis-rnaseq](https://github.com/kekeke29341/paper-brain-metastasis-rnaseq) | BioMed Research International 2017、脳転移モデルの RNA-seq 解析 |
| [paper-clinical-text-from-conversation](https://github.com/kekeke29341/paper-clinical-text-from-conversation) | NIPS 2016 Workshop「Generating Clinical Texts from Conversation」（2026 年改訂版） |
| [paper-hepatorenal-syndrome-emr](https://github.com/kekeke29341/paper-hepatorenal-syndrome-emr) | NIPS 2015 Clinical Workshop「Early Detection of Hepatorenal Syndrome from Medical Records」（2026 年改訂版） |
| [paper-radiology-report-word2vec](https://github.com/kekeke29341/paper-radiology-report-word2vec) | Word2vec の放射線科検査報告書への応用（JAMI 2014）の KAKEN 報告書 |

### アプリケーション

| リポジトリ | 内容 |
|---|---|
| [hyper_evm](https://github.com/kekeke29341/hyper_evm) | HyperEVM 向け Project X の代理 LP とフロントエンド |
| [dubai-market](https://github.com/kekeke29341/dubai-market) | Dubai 向けのフリマ（Next.js と Supabase） |
| [laterpay](https://github.com/kekeke29341/laterpay) | Sepolia 上の USDT 後払い |

### 機械学習の試作

| リポジトリ | 内容 |
|---|---|
| [llm_rag_finetune_platform](https://github.com/kekeke29341/llm_rag_finetune_platform) | RAG 検索とファインチューン比較の Streamlit 試作 |
| [rlhf](https://github.com/kekeke29341/rlhf) | RLHF と DPO の差を見るシミュレーション |
| [titanic_fastapi](https://github.com/kekeke29341/titanic_fastapi) | Titanic 生存予測 API の試作 |

### 相場とブロックチェーンの試作

| リポジトリ | 内容 |
|---|---|
| [hftStrategy](https://github.com/kekeke29341/hftStrategy) | 先物マーケットメイクの短いバックテスト |
| [optionTest](https://github.com/kekeke29341/optionTest) | 指数の日次価格を使ったストラドルの単純化 |
| [binanceBacktest](https://github.com/kekeke29341/binanceBacktest) | Binance のブレイクアウト試作 |
| [uniswapv3-market-strategy](https://github.com/kekeke29341/uniswapv3-market-strategy) | Uniswap v3 の手数料バックテストと流動性供給スクリプト |
| [EthereumLottery](https://github.com/kekeke29341/EthereumLottery) | くじコントラクトの未完成試作 |

### 研究コード（2014–2017）

医学部在学中から大学院初期の実験です。Python 2 や Chainer を前提にしているものがあります。

- カルテと文書: [deepKarte](https://github.com/kekeke29341/deepKarte)、[generating_karte](https://github.com/kekeke29341/generating_karte)、[Login_Doctor_Karte](https://github.com/kekeke29341/Login_Doctor_Karte)
- 画像特徴: [k-means](https://github.com/kekeke29341/k-means)、[nn_sift](https://github.com/kekeke29341/nn_sift)、[SIFT_Feature_for_eye_images](https://github.com/kekeke29341/SIFT_Feature_for_eye_images)、[Analyzing_Dermatology](https://github.com/kekeke29341/Analyzing_Dermatology)、[derm_demo](https://github.com/kekeke29341/derm_demo)、[Medical_Image_Mitosis_contest](https://github.com/kekeke29341/Medical_Image_Mitosis_contest)
- ネットワークとオミックス: [hcc_1937](https://github.com/kekeke29341/hcc_1937)、[comparison](https://github.com/kekeke29341/comparison)、[heterogenity](https://github.com/kekeke29341/heterogenity)、[Network_compare](https://github.com/kekeke29341/Network_compare)、[Analysis_Metabolic_pathway](https://github.com/kekeke29341/Analysis_Metabolic_pathway)、[exome_analysis](https://github.com/kekeke29341/exome_analysis)、[dpl](https://github.com/kekeke29341/dpl)、[Gene_matched](https://github.com/kekeke29341/Gene_matched)、[hrs](https://github.com/kekeke29341/hrs)、[visualize_network](https://github.com/kekeke29341/visualize_network)
- その他: [Modeling_cancer_stochastic-process](https://github.com/kekeke29341/Modeling_cancer_stochastic-process)、[RecordConversation](https://github.com/kekeke29341/RecordConversation)

## フォーク

次の 4 つは上流のコピーです。手を入れたプロジェクトとしては見ていません。

- [caffe](https://github.com/kekeke29341/caffe)（BVLC/caffe）
- [neo](https://github.com/kekeke29341/neo)（neo-project/neo）
- [gym-anytrading](https://github.com/kekeke29341/gym-anytrading)（AminHP/gym-anytrading）
- [Image-Captioning](https://github.com/kekeke29341/Image-Captioning)（Div-Infinity/Image-Captioning）
