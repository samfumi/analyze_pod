# モジュール仕様書：古物・壺の隠蔽絵柄認識AI

各 Python モジュールの関数・クラス仕様。実装時は `src/` 配下に配置する。

## 1. 共通規約

| 項目 | 規約 |
|------|------|
| 言語 | Python 3.10+ |
| 型ヒント | 全 public 関数に必須 |
| docstring | 日本語、Args / Returns / Raises を記載 |
| ログ | `logging` モジュール、モジュール名ロガー |
| 設定 | YAML/JSON + `config.py` で読み込み |
| 例外 | ドメイン例外は `src/utils/exceptions.py` に集約（将来） |

---

## 2. scraper.py — 画像自動クローラー

### 2.1 責務

ルーブル美術館公開コレクションからキーワード検索で画像 URL を収集し、ローカル保存およびメタデータ JSON 生成。

### 2.2 主要関数

#### `search_collection(keywords: list[str], max_results: int = 100) -> list[SearchResult]`

| 項目 | 内容 |
|------|------|
| 説明 | キーワードでコレクション検索し、結果一覧を返す |
| 入力 | `keywords`: 検索語リスト、`max_results`: 上限件数 |
| 出力 | `SearchResult` のリスト（id, url, title） |
| 例外 | `ScraperNetworkError`, `ScraperParseError` |

#### `download_image(result: SearchResult, output_dir: Path, delay_sec: float = 2.0) -> ImageMetadata`

| 項目 | 内容 |
|------|------|
| 説明 | 画像をダウンロードしメタデータ JSON を保存 |
| 入力 | 検索結果、保存先、待機秒数（≥2.0） |
| 出力 | `ImageMetadata`（data_model.md 準拠） |
| 例外 | `DownloadError`, `LicenseNotAllowedError` |

#### `run_scraper(config_path: Path) -> ScraperReport`

| 項目 | 内容 |
|------|------|
| 説明 | 設定ファイルに基づき一括クロール実行 |
| 出力 | 成功/失敗件数、スキップ理由のレポート |
| CLI | `python -m src.scraper --config configs/scraper.yaml` |

### 2.3 データクラス

```python
@dataclass
class SearchResult:
    id: str
    source_url: str
    title: str
    thumbnail_url: str | None

@dataclass
class ScraperReport:
    total_found: int
    downloaded: int
    skipped: int
    failed: int
    errors: list[str]
```

---

## 3. annotate.py — SAM アノテーション支援

### 3.1 責務

事前学習 SAM を用い候補マスクを生成。**SAM は学習しない（推論のみ）**。

### 3.2 主要関数

#### `load_sam_model(model_type: str = "vit_b", checkpoint_path: Path | None = None) -> SamPredictor`

| 項目 | 内容 |
|------|------|
| 説明 | SAM モデルをロードし Predictor を返す |
| 入力 | モデル種別、チェックポイントパス |
| 出力 | `SamPredictor` インスタンス |

#### `generate_mask_auto(predictor: SamPredictor, image: np.ndarray) -> np.ndarray`

| 項目 | 内容 |
|------|------|
| 説明 | 自動マスク生成（AMG または中心点プロンプト） |
| 入力 | Predictor、RGB 画像（H×W×3） |
| 出力 | バイナリマスク（H×W、uint8 0/255） |

#### `generate_mask_from_points(predictor, image, points: list[tuple[int,int,int]]) -> np.ndarray`

| 項目 | 内容 |
|------|------|
| 説明 | 前景/背景クリック点からマスク生成 |
| 入力 | points: (x, y, label) のリスト、label 1=前景 0=背景 |

#### `annotate_image(image_path: Path, output_dir: Path, method: str = "sam_auto") -> Annotation`

| 項目 | 内容 |
|------|------|
| 説明 | 単一画像のアノテーション実行、JSON + PNG 保存 |
| 出力 | `Annotation`（data_model.md 準拠） |

#### `run_annotation_batch(input_dir: Path, output_dir: Path, config: dict) -> BatchReport`

| 項目 | 内容 |
|------|------|
| 説明 | ディレクトリ内全画像をバッチ処理 |

---

## 4. review.py — 目視選別ツール

### 4.1 責務

SAM 候補マスクに対し、採用/却下およびマスク修正を行う CUI/GUI。

### 4.2 主要関数

#### `load_review_item(image_path: Path, mask_path: Path) -> ReviewItem`

| 項目 | 内容 |
|------|------|
| 説明 | レビュー対象の画像・マスクをロード |
| 出力 | `ReviewItem(image, mask, metadata)` |

#### `save_review_result(result: ReviewResult, output_path: Path) -> None`

| 項目 | 内容 |
|------|------|
| 説明 | レビュー結果 JSON を保存 |

#### `run_review_cli(items_dir: Path, output_dir: Path) -> None`

| 項目 | 内容 |
|------|------|
| 説明 | CUI レビューループ |
| 操作 | `y`=採用, `n`=却下, `e`=マスク編集（将来）, `s`=スキップ, `q`=終了 |

#### `run_review_gui(items_dir: Path, output_dir: Path) -> None`

| 項目 | 内容 |
|------|------|
| 説明 | GUI レビュー（OpenCV ウィンドウまたは tkinter） |
| v1 | CUI 優先、GUI は Should |

---

## 5. dataset_prep.py — データセット整理

### 5.1 責務

採用済み（`accepted`）画像・マスクを train/val/test に分割し manifest を生成。

### 5.2 主要関数

#### `collect_accepted(reviewed_dir: Path, annotations_dir: Path) -> list[DatasetItem]`

| 項目 | 内容 |
|------|------|
| 説明 | accepted レビュー結果と対応マスクを収集 |
| 出力 | `DatasetItem(image_id, image_path, mask_path)` リスト |

#### `split_dataset(items: list[DatasetItem], ratios: tuple[float,float,float], seed: int) -> dict[str, list[DatasetItem]]`

| 項目 | 内容 |
|------|------|
| 説明 | 層化なしランダム分割（v1） |
| 入力 | デフォルト ratios=(0.7, 0.15, 0.15) |

#### `build_dataset(items_by_split: dict, output_dir: Path, copy_files: bool = True) -> Path`

| 項目 | 内容 |
|------|------|
| 説明 | ディレクトリ構造作成、ファイルコピー、manifest 書き出し |
| 出力 | `dataset_manifest.json` パス |

#### `validate_dataset(manifest_path: Path) -> ValidationReport`

| 項目 | 内容 |
|------|------|
| 説明 | 画像-マスクペア整合性、解像度一致、重複チェック |

---

## 6. augment.py — データオーグメンテーション

### 6.1 責務

学習時の画像・マスク同期拡張（少データ対策）。

### 6.2 主要関数

#### `get_train_transforms(config: AugmentConfig) -> Callable`

| 項目 | 内容 |
|------|------|
| 説明 | 学習用 transform パイプラインを返す |
| 含む | ランダム水平反転、コントラスト、ガウシアンノイズ、ランダムクロップリサイズ |
| 注意 | マスクには補間せず nearest で同期変換 |

#### `apply_augmentation(image: Tensor, mask: Tensor, transforms) -> tuple[Tensor, Tensor]`

| 項目 | 内容 |
|------|------|
| 入力 | image: (3,H,W), mask: (1,H,W) |
| 出力 | 同形状テンソル |

#### `AugmentConfig`（dataclass）

```python
@dataclass
class AugmentConfig:
    contrast_range: tuple[float, float] = (0.8, 1.2)
    noise_std: float = 0.02
    horizontal_flip: bool = True
    random_crop: bool = True
    crop_scale: tuple[float, float] = (0.8, 1.0)
```

---

## 7. unet.py — U-Net モデル

### 7.1 責務

セグメンテーション用 U-Net のモデル定義、構築、ロード。

### 7.2 主要クラス・関数

#### `class UNet(nn.Module)`

| 項目 | 内容 |
|------|------|
| 説明 | 標準 U-Net（Encoder-Decoder + Skip Connection） |
| 入力 | (B, 3, H, W) |
| 出力 | (B, 1, H, W) logits |

#### `build_unet(config: UNetConfig) -> UNet`

| 項目 | 内容 |
|------|------|
| 説明 | 設定から U-Net インスタンス生成 |

#### `load_checkpoint(model: UNet, checkpoint_path: Path, device: torch.device) -> dict`

| 項目 | 内容 |
|------|------|
| 説明 | チェックポイントから重みロード |
| 出力 | checkpoint dict（metadata 含む） |

#### `UNetConfig`（dataclass）

```python
@dataclass
class UNetConfig:
    in_channels: int = 3
    out_channels: int = 1
    base_features: int = 64
    depth: int = 4
```

---

## 8. train.py — 学習ループ

### 8.1 責務

U-Net の学習、検証、チェックポイント保存。**教師信号はアノテーション済みマスク領域のみ**。

### 8.2 主要関数

#### `build_dataloader(manifest_path: Path, split: str, config: TrainConfig) -> DataLoader`

| 項目 | 内容 |
|------|------|
| 説明 | manifest から DataLoader 構築 |
| 前処理 | リサイズ、正規化（ImageNet mean/std または 0.5） |

#### `compute_loss(pred: Tensor, target: Tensor, loss_type: str = "bce_dice") -> Tensor`

| 項目 | 内容 |
|------|------|
| 説明 | BCE + Dice Loss 組み合わせ |
| 入力 | pred: (B,1,H,W) logits, target: (B,1,H,W) 0/1 |

#### `train_epoch(model, loader, optimizer, device, config) -> float`

| 項目 | 内容 |
|------|------|
| 出力 | 平均 training loss |

#### `validate_epoch(model, loader, device) -> dict[str, float]`

| 項目 | 内容 |
|------|------|
| 出力 | `{"loss": float, "dice": float, "iou": float}` |

#### `run_training(config_path: Path) -> Path`

| 項目 | 内容 |
|------|------|
| 説明 | 学習全体実行 |
| 出力 | best チェックポイントパス |
| 機能 | Early Stopping, TensorBoard ログ（Should） |

---

## 9. infer.py — 推論・輪郭抽出

### 9.1 責務

U-Net 推論 → バイナリマスク → **OpenCV 輪郭抽出** → ルールベースラベル → オーバレイ生成。

### 9.2 主要関数

#### `preprocess_image(image: np.ndarray, input_size: tuple[int,int]) -> tuple[Tensor, dict]`

| 項目 | 内容 |
|------|------|
| 説明 | リサイズ・正規化。逆変換用メタを返す |
| 出力 | tensor, `{"scale", "pad", "original_size"}` |

#### `postprocess_mask(logits: Tensor, threshold: float = 0.5) -> np.ndarray`

| 項目 | 内容 |
|------|------|
| 出力 | バイナリマスク uint8 (H×W) |

#### `extract_contours(mask: np.ndarray, min_area: int = 100) -> list[ContourInfo]`

| 項目 | 内容 |
|------|------|
| 説明 | OpenCV `findContours` + 簡略化 |
| 実装 | `src/utils/contour_utils.py` に委譲可 |

#### `draw_overlay(image: np.ndarray, contours: list[ContourInfo], color=(0,255,0)) -> np.ndarray`

| 項目 | 内容 |
|------|------|
| 説明 | 原画像に輪郭線を描画 |

#### `predict(image: np.ndarray | Path | bytes, checkpoint_path: Path, config: InferConfig) -> PredictResult`

| 項目 | 内容 |
|------|------|
| 説明 | 推論パイプライン全体 |
| 出力 | `PredictResult`（label, confidence, contours, overlay, ...） |

#### `run_inference_cli(input_path: Path, output_dir: Path, config_path: Path) -> None`

| 項目 | 内容 |
|------|------|
| 説明 | 単体/バッチ CLI 推論 |

### 9.3 PredictResult（dataclass）

```python
@dataclass
class PredictResult:
    label: str                    # pattern_detected | no_pattern
    confidence: float
    mask: np.ndarray
    mask_area_ratio: float
    contours: list[ContourInfo]
    overlay: np.ndarray
    inference_time_ms: int
```

---

## 10. api.py — FastAPI Web API

### 10.1 責務

`/health`, `/predict` エンドポイント提供。起動時に U-Net チェックポイントをロード。

### 10.2 主要構成

#### `app: FastAPI`

アプリケーションインスタンス。

#### `@app.on_event("startup") async def load_model()`

| 項目 | 内容 |
|------|------|
| 説明 | チェックポイント読み込み、グローバル model 変数に保持 |

#### `@app.get("/health") async def health() -> HealthResponse`

api_spec.md 準拠。

#### `@app.post("/predict") async def predict(file: UploadFile, ...) -> PredictResponse`

| 項目 | 内容 |
|------|------|
| 説明 | 画像バリデーション → `infer.predict()` → レスポンス整形 |
| バリデーション | 形式、サイズ、次元 |
| エラー | api_spec.md エラーコード準拠 |

#### 依存関数

| 関数 | 説明 |
|------|------|
| `validate_upload(file) -> bytes` | 形式・サイズ検証 |
| `encode_overlay_base64(overlay: np.ndarray) -> str` | PNG Base64 エンコード |

---

## 11. utils/ — ユーティリティ

### 11.1 contour_utils.py

#### `find_contours(mask: np.ndarray, min_area: int, simplify_epsilon: float) -> list[ContourInfo]`

OpenCV 輪郭抽出の共通実装。

### 11.2 label_rules.py

#### `assign_label(mask_area_ratio: float, contours: list[ContourInfo], min_contour_area: int) -> tuple[str, float]`

| 項目 | 内容 |
|------|------|
| 説明 | v1 ルールベースラベル判定 |
| 出力 | `(label, confidence)` |
| ルール | requirements.md / api_spec.md 参照 |

```python
def assign_label(mask_area_ratio, contours, min_contour_area=100):
    valid = [c for c in contours if c.area >= min_contour_area]
    if mask_area_ratio >= 0.01 and len(valid) >= 1:
        confidence = min(1.0, mask_area_ratio * 10)  # 例
        return "pattern_detected", confidence
    return "no_pattern", 1.0 - min(1.0, mask_area_ratio * 10)
```

### 11.3 io_utils.py

- `load_image(path) -> np.ndarray`
- `save_json(data, path) -> None`
- `load_json(path) -> dict`

### 11.4 config.py

#### `load_config(path: Path) -> dict`

YAML/JSON 設定読み込み。

---

## 12. モジュール依存関係

```mermaid
flowchart BT
    api --> infer
    infer --> unet
    infer --> contour_utils
    infer --> label_rules
    train --> unet
    train --> augment
    train --> dataset_prep
    dataset_prep --> review
    annotate --> io_utils
    scraper --> io_utils
    review --> io_utils
    api --> config
    train --> config
    infer --> config
```

## 13. v2 追加モジュール（将来・参考）

| モジュール | 責務 |
|------------|------|
| `crop.py` | セグメント bbox からクロップ領域抽出 |
| `classifier.py` | ResNet ベース絵柄タイプ分類 |
| `train_classifier.py` | 分類器学習（v1 U-Net とは独立） |

マルチタスク学習は採用しない。v2 モジュールは v1 推論結果に後段追加する。

## 14. 関連ドキュメント

- [architecture.md](./architecture.md)
- [api_spec.md](./api_spec.md)
- [data_model.md](./data_model.md)
- [implementation_plan.md](./implementation_plan.md)
