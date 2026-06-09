# データモデル仕様：古物・壺の隠蔽絵柄認識AI

本ドキュメントは、プロジェクト全体で使用する JSON スキーマ、ファイル命名規則、データセット形式、チェックポイント形式を定義する。

## 1. ファイル命名規則

| 種別 | パターン | 例 |
|------|----------|-----|
| 生画像 | `{source_id}_{slug}.jpg` | `louvre_12345_vase-red-figure.jpg` |
| メタデータ | `{source_id}_{slug}.json` | `louvre_12345_vase-red-figure.json` |
| 候補マスク（SAM） | `{image_stem}_sam.png` | `louvre_12345_vase-red-figure_sam.png` |
| 確定マスク | `{image_stem}_mask.png` | `louvre_12345_vase-red-figure_mask.png` |
| レビュー結果 | `{image_stem}_review.json` | `louvre_12345_vase-red-figure_review.json` |
| チェックポイント | `{run_id}_epoch{N}_dice{D:.4f}.pt` | `20260609_001_epoch50_dice0.7234.pt` |

- `image_stem`: 拡張子を除いた画像ファイル名
- マスク PNG: 単チャンネル、前景=255、背景=0

## 2. 画像メタデータ（Metadata）

クローラーが `data/raw/metadata/` に保存する JSON。

### 2.1 スキーマ

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ImageMetadata",
  "type": "object",
  "required": ["id", "source", "source_url", "image_path", "license", "collected_at"],
  "properties": {
    "id": {
      "type": "string",
      "description": "一意 ID（例: louvre_12345）"
    },
    "source": {
      "type": "string",
      "enum": ["louvre"],
      "description": "データソース識別子"
    },
    "source_url": {
      "type": "string",
      "format": "uri",
      "description": "原ページ URL"
    },
    "image_url": {
      "type": "string",
      "format": "uri",
      "description": "ダウンロード元画像 URL"
    },
    "image_path": {
      "type": "string",
      "description": "ローカル保存パス（data/raw/ からの相対）"
    },
    "title": {
      "type": "string",
      "description": "作品名"
    },
    "keywords": {
      "type": "array",
      "items": { "type": "string" },
      "description": "検索キーワード"
    },
    "license": {
      "type": "object",
      "required": ["name"],
      "properties": {
        "name": { "type": "string", "description": "例: Public Domain, CC0" },
        "url": { "type": "string", "format": "uri" },
        "commercial_use_allowed": { "type": "boolean" }
      }
    },
    "dimensions": {
      "type": "object",
      "properties": {
        "width": { "type": "integer" },
        "height": { "type": "integer" }
      }
    },
    "collected_at": {
      "type": "string",
      "format": "date-time",
      "description": "収集日時（ISO 8601）"
    },
    "scraper_version": {
      "type": "string"
    }
  }
}
```

### 2.2 例

```json
{
  "id": "louvre_12345",
  "source": "louvre",
  "source_url": "https://collections.louvre.fr/...",
  "image_url": "https://collections.louvre.fr/.../image.jpg",
  "image_path": "images/louvre_12345_vase-red-figure.jpg",
  "title": "Attic red-figure vase",
  "keywords": ["vase", "pottery"],
  "license": {
    "name": "Public Domain",
    "url": "https://...",
    "commercial_use_allowed": true
  },
  "dimensions": { "width": 2048, "height": 1536 },
  "collected_at": "2026-06-09T10:30:00+09:00",
  "scraper_version": "0.1.0"
}
```

## 3. アノテーション（Annotation）

SAM 出力および人間修正後のマスク情報。`data/annotations/` に保存。

### 3.1 スキーマ

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Annotation",
  "type": "object",
  "required": ["image_id", "image_path", "mask_path", "created_at", "method"],
  "properties": {
    "image_id": { "type": "string" },
    "image_path": { "type": "string" },
    "mask_path": { "type": "string", "description": "確定または候補マスク PNG パス" },
    "sam_mask_path": {
      "type": "string",
      "description": "SAM 生出力マスク（修正前）"
    },
    "method": {
      "type": "string",
      "enum": ["sam_auto", "sam_point", "manual"],
      "description": "アノテーション生成方法"
    },
    "sam_params": {
      "type": "object",
      "properties": {
        "model": { "type": "string", "default": "vit_b" },
        "points": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "x": { "type": "number" },
              "y": { "type": "number" },
              "label": { "type": "integer", "description": "1=前景, 0=背景" }
            }
          }
        }
      }
    },
    "mask_stats": {
      "type": "object",
      "properties": {
        "foreground_ratio": { "type": "number" },
        "width": { "type": "integer" },
        "height": { "type": "integer" }
      }
    },
    "created_at": { "type": "string", "format": "date-time" },
    "updated_at": { "type": "string", "format": "date-time" },
    "annotator": { "type": "string", "description": "作業者 ID（任意）" }
  }
}
```

### 3.2 例

```json
{
  "image_id": "louvre_12345",
  "image_path": "data/raw/images/louvre_12345_vase-red-figure.jpg",
  "mask_path": "data/annotations/louvre_12345_vase-red-figure_mask.png",
  "sam_mask_path": "data/annotations/louvre_12345_vase-red-figure_sam.png",
  "method": "sam_auto",
  "sam_params": { "model": "vit_b" },
  "mask_stats": {
    "foreground_ratio": 0.038,
    "width": 2048,
    "height": 1536
  },
  "created_at": "2026-06-09T11:00:00+09:00",
  "updated_at": "2026-06-09T11:15:00+09:00"
}
```

## 4. レビュー結果（Review Result）

目視選別の結果。`data/reviewed/` に保存。

### 4.1 スキーマ

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ReviewResult",
  "type": "object",
  "required": ["image_id", "decision", "reviewed_at"],
  "properties": {
    "image_id": { "type": "string" },
    "decision": {
      "type": "string",
      "enum": ["accepted", "rejected"],
      "description": "学習データセット採用可否"
    },
    "reject_reason": {
      "type": "string",
      "enum": [
        "no_pattern_visible",
        "bad_mask",
        "wrong_object",
        "license_issue",
        "low_quality",
        "other"
      ]
    },
    "reject_note": { "type": "string" },
    "mask_modified": {
      "type": "boolean",
      "description": "レビュー時にマスクを修正したか"
    },
    "final_mask_path": {
      "type": "string",
      "description": "修正後マスク（mask_modified=true 時）"
    },
    "reviewed_at": { "type": "string", "format": "date-time" },
    "reviewer": { "type": "string" }
  }
}
```

### 4.2 例

```json
{
  "image_id": "louvre_12345",
  "decision": "accepted",
  "mask_modified": true,
  "final_mask_path": "data/annotations/louvre_12345_vase-red-figure_mask.png",
  "reviewed_at": "2026-06-09T11:20:00+09:00",
  "reviewer": "user_01"
}
```

## 5. データセット形式（Dataset）

`dataset_prep` が生成する train / val / test 構成。

### 5.1 ディレクトリ構造

```
data/dataset/
├── dataset_manifest.json
├── train/
│   ├── images/
│   │   └── {image_id}.jpg
│   └── masks/
│       └── {image_id}_mask.png
├── val/
│   ├── images/
│   └── masks/
└── test/
    ├── images/
    └── masks/
```

### 5.2 dataset_manifest.json スキーマ

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DatasetManifest",
  "type": "object",
  "required": ["version", "splits", "created_at"],
  "properties": {
    "version": { "type": "string", "example": "1.0.0" },
    "description": { "type": "string" },
    "splits": {
      "type": "object",
      "properties": {
        "train": { "$ref": "#/definitions/splitInfo" },
        "val": { "$ref": "#/definitions/splitInfo" },
        "test": { "$ref": "#/definitions/splitInfo" }
      }
    },
    "split_ratio": {
      "type": "object",
      "properties": {
        "train": { "type": "number" },
        "val": { "type": "number" },
        "test": { "type": "number" }
      }
    },
    "total_accepted": { "type": "integer" },
    "image_size_target": {
      "type": "object",
      "properties": {
        "width": { "type": "integer" },
        "height": { "type": "integer" }
      },
      "description": "学習時リサイズ目標（例: 512x512）"
    },
    "seed": { "type": "integer" },
    "created_at": { "type": "string", "format": "date-time" }
  },
  "definitions": {
    "splitInfo": {
      "type": "object",
      "required": ["count", "items"],
      "properties": {
        "count": { "type": "integer" },
        "items": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["image_id", "image_path", "mask_path"],
            "properties": {
              "image_id": { "type": "string" },
              "image_path": { "type": "string" },
              "mask_path": { "type": "string" }
            }
          }
        }
      }
    }
  }
}
```

### 5.3 教師信号の定義（v1）

| 項目 | 仕様 |
|------|------|
| 入力 | RGB 画像（3 チャンネル） |
| 教師 | バイナリマスク（1 チャンネル、0/255） |
| 学習対象 | アノテーション済み前景領域のみ |
| ラベル（分類） | v1 では学習に含めない（推論時ルールベース） |

## 6. 推論結果（Inference Result）

CLI / API 内部で使用する推論結果モデル（`data/inference/` に保存する場合）。

### 6.1 スキーマ

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "InferenceResult",
  "type": "object",
  "required": ["image_id", "label", "confidence", "contours", "created_at"],
  "properties": {
    "image_id": { "type": "string" },
    "source_path": { "type": "string" },
    "label": {
      "type": "string",
      "enum": ["pattern_detected", "no_pattern"]
    },
    "confidence": { "type": "number", "minimum": 0, "maximum": 1 },
    "segmentation": {
      "type": "object",
      "properties": {
        "mask_path": { "type": "string" },
        "mask_area_ratio": { "type": "number" },
        "threshold_used": { "type": "number" }
      }
    },
    "contours": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": { "type": "integer" },
          "area": { "type": "number" },
          "perimeter": { "type": "number" },
          "bbox": {
            "type": "array",
            "items": { "type": "integer" },
            "minItems": 4,
            "maxItems": 4
          },
          "points": {
            "type": "array",
            "items": {
              "type": "array",
              "items": { "type": "integer" },
              "minItems": 2,
              "maxItems": 2
            }
          }
        }
      }
    },
    "overlay_path": { "type": "string" },
    "inference_time_ms": { "type": "integer" },
    "checkpoint_id": { "type": "string" },
    "created_at": { "type": "string", "format": "date-time" }
  }
}
```

## 7. チェックポイント（Checkpoint）

U-Net 学習成果物。`models/checkpoints/` に保存。

### 7.1 ファイル形式

PyTorch `.pt` ファイル。以下の dict を `torch.save` で保存:

```python
{
    "model_state_dict": ...,      # U-Net 重み
    "optimizer_state_dict": ...,  # オプション（推論時不要）
    "epoch": int,
    "best_dice": float,
    "config": { ... },            # 学習設定スナップショット
    "metadata": { ... }             # 下記スキーマ
}
```

### 7.2 metadata スキーマ

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CheckpointMetadata",
  "type": "object",
  "required": ["run_id", "model_arch", "created_at"],
  "properties": {
    "run_id": { "type": "string", "example": "20260609_001" },
    "model_arch": { "type": "string", "example": "unet_v1" },
    "model_version": { "type": "string", "example": "v1-unet" },
    "input_size": {
      "type": "object",
      "properties": {
        "width": { "type": "integer" },
        "height": { "type": "integer" }
      }
    },
    "dataset_manifest": { "type": "string", "description": "使用 dataset_manifest.json パス" },
    "train_samples": { "type": "integer" },
    "val_samples": { "type": "integer" },
    "best_dice": { "type": "number" },
    "best_epoch": { "type": "integer" },
    "hyperparameters": {
      "type": "object",
      "properties": {
        "learning_rate": { "type": "number" },
        "batch_size": { "type": "integer" },
        "epochs": { "type": "integer" },
        "loss": { "type": "string", "example": "bce_dice" },
        "augmentation": { "type": "string" }
      }
    },
    "pytorch_version": { "type": "string" },
    "created_at": { "type": "string", "format": "date-time" },
    "notes": { "type": "string" }
  }
}
```

### 7.3 シンボリックリンク

運用上、`models/checkpoints/best.pt` を最新最良チェックポイントへのシンボリックリンクとする（API デフォルト読み込み先）。

## 8. 設定ファイル（Config）

`configs/` 配下の YAML。主要フィールド:

### 8.1 train.yaml（例）

```yaml
run_id: "20260609_001"
seed: 42
data:
  manifest_path: "data/dataset/dataset_manifest.json"
  input_size: [512, 512]
model:
  arch: "unet_v1"
  in_channels: 3
  out_channels: 1
training:
  batch_size: 4
  epochs: 100
  learning_rate: 0.0001
  early_stopping_patience: 15
  loss: "bce_dice"
augmentation:
  contrast_range: [0.8, 1.2]
  noise_std: 0.02
  random_crop: true
output:
  checkpoint_dir: "models/checkpoints"
```

## 9. v2 拡張データ（将来・参考）

v2 二段階分類用の追加スキーマ。v1 では作成しない。

### 9.1 PatternTypeLabel

```json
{
  "image_id": "louvre_12345",
  "pattern_type": "floral",
  "labeled_at": "2026-07-01T00:00:00+09:00",
  "source": "manual"
}
```

### 9.2 ClassificationCheckpoint metadata 追加フィールド

```json
{
  "model_arch": "resnet18",
  "model_version": "v2-resnet",
  "classes": ["geometric", "floral", "animal", "abstract", "unknown"]
}
```

## 10. データ整合性ルール

1. すべての `image_id` はメタデータ JSON の `id` と一致すること
2. マスク PNG は対応画像と同一解像度であること
3. `accepted` のレビュー結果のみ dataset_manifest に含めること
4. train/val/test に同一 `image_id` が重複しないこと
5. チェックポイントの `dataset_manifest` は学習に使用した manifest への参照を保持すること

## 11. 関連ドキュメント

- [architecture.md](./architecture.md)
- [api_spec.md](./api_spec.md)
- [module_spec.md](./module_spec.md)
