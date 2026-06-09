# API 仕様書：古物・壺の隠蔽絵柄認識AI

FastAPI による REST API 仕様。v1 は U-Net セグメンテーション + OpenCV 輪郭抽出 + ルールベースラベル（`pattern_detected` / `no_pattern`）を返却する。

## 1. 概要

| 項目 | 内容 |
|------|------|
| フレームワーク | FastAPI |
| ASGI サーバー | uvicorn |
| ベース URL（開発） | `http://localhost:8000` |
| API バージョン | v1 |
| 認証 | v1 ではなし（将来 API Key 検討） |
| Content-Type（リクエスト） | `multipart/form-data`（/predict） |
| Content-Type（レスポンス） | `application/json` |

## 2. エンドポイント一覧

| メソッド | パス | 説明 |
|----------|------|------|
| GET | `/health` | サービス・モデルの稼働状態確認 |
| POST | `/predict` | 画像推論（セグメント・輪郭・ラベル・オーバレイ） |

## 3. GET `/health`

### 3.1 説明

API サーバーおよび推論モデルの読み込み状態を返す。ロードバランサ・監視用。

### 3.2 リクエスト

- パラメータ: なし
- ボディ: なし

### 3.3 レスポンス

#### 200 OK — 正常

```json
{
  "status": "ok",
  "model_loaded": true,
  "model_version": "v1-unet",
  "checkpoint_path": "models/checkpoints/best.pt",
  "timestamp": "2026-06-09T12:00:00+09:00"
}
```

#### 200 OK — モデル未ロード（degraded）

モデルファイル欠損等で推論不可だがプロセスは稼働中の場合:

```json
{
  "status": "degraded",
  "model_loaded": false,
  "model_version": "v1-unet",
  "checkpoint_path": "models/checkpoints/best.pt",
  "error": "Checkpoint file not found",
  "timestamp": "2026-06-09T12:00:00+09:00"
}
```

#### 503 Service Unavailable

サーバー起動失敗等:

```json
{
  "status": "error",
  "model_loaded": false,
  "error": "Service initialization failed",
  "timestamp": "2026-06-09T12:00:00+09:00"
}
```

### 3.4 レスポンススキーマ

| フィールド | 型 | 必須 | 説明 |
|------------|-----|------|------|
| status | string | ✓ | `ok` / `degraded` / `error` |
| model_loaded | boolean | ✓ | U-Net チェックポイントがメモリにロード済みか |
| model_version | string | | モデル識別子 |
| checkpoint_path | string | | 使用中チェックポイントパス |
| error | string | | 異常時のメッセージ |
| timestamp | string (ISO 8601) | ✓ | 応答生成時刻 |

## 4. POST `/predict`

### 4.1 説明

アップロードされた壺・古物画像に対し、以下を実行して返却する:

1. U-Net によるセグメンテーション
2. OpenCV による輪郭抽出
3. ルールベースによる `pattern_detected` / `no_pattern` 判定
4. 輪郭オーバレイ画像（Base64）

### 4.2 リクエスト

**Content-Type**: `multipart/form-data`

| フィールド | 型 | 必須 | 説明 |
|------------|-----|------|------|
| file | file (binary) | ✓ | 入力画像（JPG または PNG） |
| threshold | float (form) | | セグメント二値化閾値（デフォルト: 0.5） |
| min_contour_area | int (form) | | 輪郭フィルタ最小面積（デフォルト: 100） |
| return_overlay | bool (form) | | オーバレイ Base64 を含めるか（デフォルト: true） |

#### cURL 例

```bash
curl -X POST "http://localhost:8000/predict" \
  -H "accept: application/json" \
  -F "file=@/path/to/vase.jpg" \
  -F "threshold=0.5" \
  -F "min_contour_area=100" \
  -F "return_overlay=true"
```

### 4.3 レスポンス — 200 OK

```json
{
  "success": true,
  "label": "pattern_detected",
  "confidence": 0.87,
  "segmentation": {
    "mask_area_ratio": 0.042,
    "threshold_used": 0.5
  },
  "contours": [
    {
      "id": 0,
      "area": 1523.5,
      "perimeter": 198.2,
      "bbox": [120, 85, 64, 48],
      "points": [[120, 85], [184, 85], [184, 133], [120, 133]]
    }
  ],
  "contour_count": 1,
  "overlay_image_base64": "iVBORw0KGgoAAAANSUhEUgAA...",
  "overlay_mime_type": "image/png",
  "inference_time_ms": 342,
  "model_version": "v1-unet"
}
```

#### ラベル `no_pattern` の例

```json
{
  "success": true,
  "label": "no_pattern",
  "confidence": 0.12,
  "segmentation": {
    "mask_area_ratio": 0.001,
    "threshold_used": 0.5
  },
  "contours": [],
  "contour_count": 0,
  "overlay_image_base64": "iVBORw0KGgoAAAANSUhEUgAA...",
  "overlay_mime_type": "image/png",
  "inference_time_ms": 298,
  "model_version": "v1-unet"
}
```

### 4.4 レスポンススキーマ

#### トップレベル

| フィールド | 型 | 必須 | 説明 |
|------------|-----|------|------|
| success | boolean | ✓ | 推論成功フラグ |
| label | string | ✓ | `pattern_detected` または `no_pattern` |
| confidence | float | ✓ | 0.0〜1.0。セグメント確信度に基づく |
| segmentation | object | ✓ | セグメント統計 |
| contours | array | ✓ | 輪郭オブジェクトのリスト |
| contour_count | int | ✓ | 有効輪郭数 |
| overlay_image_base64 | string | | Base64 エンコード PNG（return_overlay=true 時） |
| overlay_mime_type | string | | オーバレイ MIME（通常 `image/png`） |
| inference_time_ms | int | ✓ | 推論所要時間（ミリ秒） |
| model_version | string | ✓ | モデル識別子 |

#### segmentation オブジェクト

| フィールド | 型 | 説明 |
|------------|-----|------|
| mask_area_ratio | float | マスク面積 / 画像全面積 |
| threshold_used | float | 使用した二値化閾値 |

#### contour オブジェクト

| フィールド | 型 | 説明 |
|------------|-----|------|
| id | int | 輪郭 ID（0 始まり） |
| area | float | 輪郭面積（ピクセル²） |
| perimeter | float | 輪郭周長 |
| bbox | [x, y, w, h] | バウンディングボックス |
| points | [[x,y], ...] | 輪郭頂点（簡略化後） |

### 4.5 ルールベースラベル判定（v1）

| 条件 | ラベル |
|------|--------|
| `mask_area_ratio >= 0.01` かつ `contour_count >= 1` かつ 最大輪郭 `area >= min_contour_area` | `pattern_detected` |
| 上記以外 | `no_pattern` |

`confidence` はセグメント確率マップの平均値または最大値から算出（実装詳細は `module_spec.md` の `label_rules` 参照）。

## 5. エラーレスポンス

### 5.1 エラー形式（共通）

FastAPI 標準の HTTPException 形式:

```json
{
  "detail": "Human-readable error message"
}
```

拡張形式（アプリケーション層でラップする場合）:

```json
{
  "success": false,
  "error_code": "INVALID_IMAGE_FORMAT",
  "message": "Supported formats: JPG, PNG",
  "timestamp": "2026-06-09T12:00:00+09:00"
}
```

### 5.2 エラーコード一覧

| HTTP | error_code | 条件 | message 例 |
|------|------------|------|------------|
| 400 | MISSING_FILE | file フィールド未指定 | `"file field is required"` |
| 400 | INVALID_IMAGE_FORMAT | JPG/PNG 以外 | `"Supported formats: JPG, PNG"` |
| 400 | INVALID_IMAGE_DATA | デコード失敗 | `"Failed to decode image"` |
| 400 | IMAGE_TOO_LARGE | 10MB 超 | `"Image size exceeds 10MB limit"` |
| 400 | IMAGE_DIMENSION_EXCEEDED | 辺 4096px 超 | `"Image dimension exceeds 4096px"` |
| 400 | INVALID_PARAMETER | threshold 等が範囲外 | `"threshold must be between 0 and 1"` |
| 422 | VALIDATION_ERROR | Pydantic バリデーション失敗 | （FastAPI 標準 detail） |
| 503 | MODEL_NOT_LOADED | モデル未ロード | `"Model is not loaded. Check /health"` |
| 500 | INFERENCE_FAILED | 推論中例外 | `"Inference failed: <reason>"` |
| 504 | INFERENCE_TIMEOUT | 30 秒超 | `"Inference timed out after 30s"` |

## 6. Pydantic モデル定義（参考）

```python
from pydantic import BaseModel, Field
from typing import List, Optional
from datetime import datetime

class HealthResponse(BaseModel):
    status: str
    model_loaded: bool
    model_version: Optional[str] = None
    checkpoint_path: Optional[str] = None
    error: Optional[str] = None
    timestamp: datetime

class SegmentationInfo(BaseModel):
    mask_area_ratio: float
    threshold_used: float

class ContourInfo(BaseModel):
    id: int
    area: float
    perimeter: float
    bbox: List[int] = Field(..., min_length=4, max_length=4)
    points: List[List[int]]

class PredictResponse(BaseModel):
    success: bool = True
    label: str  # "pattern_detected" | "no_pattern"
    confidence: float = Field(..., ge=0.0, le=1.0)
    segmentation: SegmentationInfo
    contours: List[ContourInfo]
    contour_count: int
    overlay_image_base64: Optional[str] = None
    overlay_mime_type: Optional[str] = None
    inference_time_ms: int
    model_version: str

class ErrorResponse(BaseModel):
    success: bool = False
    error_code: str
    message: str
    timestamp: datetime
```

## 7. 起動・設定

### 7.1 環境変数

| 変数 | デフォルト | 説明 |
|------|------------|------|
| `API_HOST` | `0.0.0.0` | バインドホスト |
| `API_PORT` | `8000` | ポート |
| `CHECKPOINT_PATH` | `models/checkpoints/best.pt` | U-Net チェックポイント |
| `CONFIG_PATH` | `configs/api.yaml` | API 設定ファイル |
| `MAX_IMAGE_SIZE_MB` | `10` | 入力上限（MB） |
| `MAX_IMAGE_DIMENSION` | `4096` | 最大辺（px） |
| `INFERENCE_TIMEOUT_SEC` | `30` | 推論タイムアウト |

### 7.2 起動コマンド（参考）

```bash
uvicorn src.api:app --host 0.0.0.0 --port 8000 --reload
```

## 8. OpenAPI

FastAPI 自動生成:

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`
- OpenAPI JSON: `http://localhost:8000/openapi.json`

## 9. v2 拡張予定（参考）

将来 `/predict` レスポンスに以下フィールドを追加する可能性がある（v1 では含めない）:

```json
{
  "pattern_type": "floral",
  "pattern_type_confidence": 0.76,
  "classification_model_version": "v2-resnet"
}
```

## 10. 関連ドキュメント

- [architecture.md](./architecture.md)
- [data_model.md](./data_model.md)
- [module_spec.md](./module_spec.md) — `api.py`, `infer.py`
