# システムアーキテクチャ：古物・壺の隠蔽絵柄認識AI

本ドキュメントは `design.md` および合意済み v1/v2 方針に基づくアーキテクチャ設計である。

## 1. アーキテクチャ方針

| 方針 | 内容 |
|------|------|
| v1 推論パイプライン | U-Net セグメンテーション → OpenCV 輪郭抽出 → ルールベースラベル |
| v2 拡張（将来） | v1 パイプライン出力のクロップ → ResNet 分類（絵柄タイプ） |
| アノテーション | SAM（事前学習済み、推論のみ）で候補マスク生成 |
| 学習対象 | アノテーション済みマスク領域（バイナリセグメンテーション） |
| 輪郭生成 | 学習対象外。推論後の OpenCV ポストプロセス |
| マルチタスク学習 | 計画しない（v1/v2 とも独立パイプラインで段階的に構築） |

## 2. システム全体構成

```mermaid
flowchart TB
    subgraph Phase1["フェーズ1: データセット作成"]
        SCR[Scraper<br/>ルーブル画像収集]
        ANN[Annotate<br/>SAM 候補マスク]
        REV[Review<br/>目視選別・修正]
        PREP[Dataset Prep<br/>train/val/test 分割]
        SCR --> ANN --> REV --> PREP
    end

    subgraph Phase2["フェーズ2: 学習・推論"]
        AUG[Augment<br/>データ拡張]
        UNET[U-Net<br/>セグメンテーション]
        TRN[Train<br/>学習ループ]
        INF[Infer<br/>推論 + OpenCV 輪郭]
        PREP --> AUG --> TRN
        UNET --> TRN
        TRN --> CKPT[(Checkpoints)]
        CKPT --> INF
    end

    subgraph Phase3["フェーズ3: API"]
        API[FastAPI<br/>/predict /health]
        INF --> API
    end

    subgraph V2Future["v2（将来）"]
        CROP[Region Crop]
        RESNET[ResNet 分類]
        INF -.-> CROP -.-> RESNET
    end
```

## 3. v1 推論データフロー

```mermaid
sequenceDiagram
    participant Client
    participant API as FastAPI
    participant Infer as infer モジュール
    participant UNet as U-Net
    participant CV as OpenCV
    participant Rules as ルールベース判定

    Client->>API: POST /predict (image)
    API->>Infer: predict(image_bytes)
    Infer->>Infer: 前処理（リサイズ・正規化）
    Infer->>UNet: forward(tensor)
    UNet-->>Infer: 確率マップ / バイナリマスク
    Infer->>CV: findContours(mask)
    CV-->>Infer: 輪郭座標リスト
    Infer->>Rules: 面積・輪郭数からラベル判定
    Rules-->>Infer: pattern_detected / no_pattern
    Infer->>Infer: オーバレイ画像生成
    Infer-->>API: PredictionResult
    API-->>Client: JSON + base64 overlay
```

## 4. v2 拡張データフロー（将来）

```mermaid
flowchart LR
    IMG[入力画像] --> V1[v1 パイプライン<br/>U-Net + OpenCV]
    V1 --> MASK[セグメントマスク]
    V1 --> CONTOUR[輪郭]
    MASK --> CROP[バウンディングボックス<br/>クロップ]
    CROP --> RESNET[ResNet 分類器]
    RESNET --> TYPE[絵柄タイプラベル<br/>geometric / floral / ...]
    V1 --> PRESENCE[pattern_detected<br/>no_pattern]
```

v2 では v1 の有無判定を維持しつつ、検出領域に対する分類器を**独立モジュール**として追加する。マルチタスク学習は採用しない。

## 5. レイヤ構成

```mermaid
flowchart TB
    subgraph Presentation["プレゼンテーション層"]
        API[api.py — FastAPI]
        REVUI[review — CUI/GUI]
    end

    subgraph Application["アプリケーション層"]
        SCR[scraper.py]
        ANN[annotate.py]
        REV[review.py]
        PREP[dataset_prep.py]
        AUG[augment.py]
        TRN[train.py]
        INF[infer.py]
    end

    subgraph Domain["ドメイン / ML 層"]
        UNET[unet.py — U-Net モデル]
        POST[contour_utils — OpenCV 輪郭]
        LABEL[label_rules — ルールベースラベル]
    end

    subgraph Infrastructure["インフラ層"]
        FS[(ローカルファイルシステム<br/>data/ models/ logs/)]
        CFG[config — YAML/JSON 設定]
    end

    API --> INF
    REVUI --> REV
    SCR & ANN & REV & PREP & AUG & TRN & INF --> FS
    INF --> UNET --> POST --> LABEL
    TRN --> UNET
    ANN --> FS
```

## 6. ディレクトリ構造（計画）

```
analyze_pod/
├── design.md                 # プロジェクト概要（既存）
├── docs/                     # 設計ドキュメント
│   ├── requirements.md
│   ├── architecture.md
│   ├── api_spec.md
│   ├── data_model.md
│   ├── module_spec.md
│   └── implementation_plan.md
├── src/                      # 実装（将来）
│   ├── scraper.py
│   ├── annotate.py
│   ├── review.py
│   ├── dataset_prep.py
│   ├── augment.py
│   ├── unet.py
│   ├── train.py
│   ├── infer.py
│   ├── api.py
│   ├── config.py
│   └── utils/
│       ├── contour_utils.py
│       ├── label_rules.py
│       └── io_utils.py
├── data/
│   ├── raw/                  # クロール生画像
│   │   └── metadata/         # 画像メタデータ JSON
│   ├── annotations/          # SAM + レビュー済みマスク
│   ├── reviewed/             # 採用/却下結果
│   ├── dataset/              # train/val/test
│   │   ├── images/
│   │   └── masks/
│   └── inference/              # 推論入出力（任意）
├── models/
│   └── checkpoints/          # 学習済み U-Net
├── logs/
├── configs/                  # 学習・推論・API 設定
├── tests/
└── requirements.txt          # 依存関係（実装時）
```

## 7. コンポーネント責務

| コンポーネント | 責務 | 入力 | 出力 |
|----------------|------|------|------|
| scraper | ルーブルサイトから画像・メタデータ収集 | キーワード、保存先 | 生画像、metadata JSON |
| annotate | SAM で候補マスク生成 | 生画像 | 候補マスク PNG |
| review | 目視採用/却下、マスク修正 | 画像+候補マスク | review JSON |
| dataset_prep | 採用データの整理・分割 | reviewed データ | train/val/test |
| augment | 学習時データ拡張 | 画像+マスク | 拡張ペア |
| unet | U-Net モデル定義 | テンソル | セグメント logits |
| train | 学習ループ、チェックポイント | dataset, config | checkpoint |
| infer | 推論、輪郭、ラベル、オーバレイ | 画像, checkpoint | PredictionResult |
| api | REST エンドポイント | HTTP リクエスト | HTTP レスポンス |

## 8. モデルアーキテクチャ（U-Net v1）

```mermaid
flowchart LR
    IN["入力<br/>3×H×W"] --> ENC["Encoder<br/>畳み込み + Pool"]
    ENC --> BOT["Bottleneck"]
    BOT --> DEC["Decoder<br/>Upsample + Skip"]
    DEC --> OUT["出力<br/>1×H×W logits"]
    OUT --> SIG["Sigmoid"]
    SIG --> MASK["バイナリマスク"]
    MASK --> CV["OpenCV<br/>findContours"]
```

- **入力**: RGB 画像、学習時は固定サイズ（例: 512×512）にリサイズ
- **出力**: 1 チャンネル logits → sigmoid → 閾値 0.5 でバイナリ化
- **損失関数**: Binary Cross-Entropy + Dice Loss（組み合わせ）
- **輪郭**: モデル出力を OpenCV `findContours` に渡す（学習信号に含めない）

## 9. SAM の位置づけ

```mermaid
flowchart LR
    IMG[収集画像] --> SAM[SAM 事前学習モデル<br/>推論のみ]
    SAM --> CAND[候補マスク]
    CAND --> HUMAN[人間レビュー]
    HUMAN --> FINAL[確定マスク]
    FINAL --> DS[学習データセット]
    DS --> UNET[U-Net 学習]

    SAM -.-x TRAIN[SAM は学習しない]
```

SAM は教師データ作成の**前処理ツール**。U-Net の学習・推論パイプラインには含めない。

## 10. 設定・依存関係

| 設定ファイル | 用途 |
|--------------|------|
| `configs/scraper.yaml` | キーワード、待機時間、保存先 |
| `configs/train.yaml` | エポック、LR、バッチサイズ、Augment パラメータ |
| `configs/infer.yaml` | チェックポイントパス、閾値、輪郭パラメータ |
| `configs/api.yaml` | ホスト、ポート、モデルパス、入力上限 |

## 11. デプロイ構成（v1 想定）

```mermaid
flowchart LR
    DEV[開発環境<br/>ローカル Python] --> API[uvicorn<br/>FastAPI]
    API --> MODEL[models/checkpoints/<br/>best.pt]
    API --> LOG[logs/]
```

v1 は単一プロセス・単一 GPU/CPU 想定。コンテナ化・Kubernetes は将来検討。

## 12. セキュリティ・運用上の考慮

- クローラー: robots.txt 遵守、レート制限、User-Agent 明示
- API: 入力画像サイズ制限、ファイル形式検証
- ライセンス: メタデータに記録し、学習データ採用時に確認
- ログ: 個人情報を含まない（美術品画像のみ）

## 13. 関連ドキュメント

- [requirements.md](./requirements.md)
- [api_spec.md](./api_spec.md)
- [data_model.md](./data_model.md)
- [module_spec.md](./module_spec.md)
- [implementation_plan.md](./implementation_plan.md)
