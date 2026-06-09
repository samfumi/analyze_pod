# 実装計画：古物・壺の隠蔽絵柄認識AI

本ドキュメントは `design.md` および合意済みアーキテクチャ方針に基づく、週次 breakdown 付き実装計画である。

## 1. 合意済みアーキテクチャ方針（再掲）

| 項目 | v1 | v2（将来） |
|------|-----|------------|
| セグメンテーション | U-Net | U-Net（維持） |
| 輪郭抽出 | OpenCV ポストプロセス | 同左 |
| ラベル（有無） | ルールベース `pattern_detected` / `no_pattern` | 同左 |
| ラベル（タイプ） | なし | ResNet 二段階分類 |
| SAM | アノテーション支援のみ（学習しない） | 同左 |
| 教師信号 | アノテーション済みマスク領域のみ | 同左 + 分類ラベル |
| マルチタスク学習 | **計画しない** | **計画しない** |

## 2. 実装フェーズ概要

```mermaid
gantt
    title 実装スケジュール（目安 8 週間）
    dateFormat  YYYY-MM-DD
    section フェーズ1
    環境構築・Scraper           :w1, 2026-06-09, 7d
    SAM Annotate + Review        :w2, after w1, 7d
    Dataset Prep パイプライン    :w3, after w2, 7d
    section フェーズ2
    U-Net + Augment + Train      :w4, after w3, 14d
    Infer + OpenCV 輪郭          :w6, after w4, 7d
    section フェーズ3
    FastAPI + 結合テスト         :w7, after w6, 7d
    ドキュメント・受入           :w8, after w7, 7d
```

## 3. 週次実装計画

### Week 1: 環境構築 + Scraper

**目標**: ルーブルから画像とメタデータを自動収集できる。

| タスク | 詳細 | 成果物 |
|--------|------|--------|
| 1.1 リポジトリ初期化 | `src/`, `data/`, `configs/`, `tests/` 作成 | ディレクトリ構造 |
| 1.2 依存関係 | `requirements.txt`（PyTorch, OpenCV, FastAPI, SAM 等） | requirements.txt |
| 1.3 config 基盤 | `config.py`, `configs/scraper.yaml` | 設定読み込み |
| 1.4 scraper 実装 | 検索、ダウンロード、2 秒待機、メタデータ JSON | scraper.py |
| 1.5 単体テスト | モック HTML でパーステスト | tests/test_scraper.py |

**完了条件**: キーワード `vase` で 10 件以上ダウンロード、メタデータ JSON が data_model.md 準拠。

---

### Week 2: SAM Annotate + Review

**目標**: SAM 候補マスク生成と目視選別ができる。

| タスク | 詳細 | 成果物 |
|--------|------|--------|
| 2.1 SAM 導入 | segment-anything インストール、vit_b モデル DL | annotate.py |
| 2.2 バッチアノテーション | 生画像 → 候補マスク PNG + Annotation JSON | annotate.py |
| 2.3 review CUI | y/n/s/q 操作、ReviewResult JSON 保存 | review.py |
| 2.4 パイプライン接続 | scraper 出力 → annotate → review | CLI エントリポイント |

**完了条件**: 50 枚以上のアノテーション候補生成、10 枚以上をレビュー完了。

**注意**: SAM は推論のみ。ファインチューニングコードは書かない。

---

### Week 3: Dataset Prep

**目標**: accepted データから train/val/test manifest を生成。

| タスク | 詳細 | 成果物 |
|--------|------|--------|
| 3.1 collect_accepted | review JSON から採用データ収集 | dataset_prep.py |
| 3.2 split + build | 70/15/15 分割、ファイルコピー | dataset_prep.py |
| 3.3 validate | 解像度一致、重複チェック | validate_dataset |
| 3.4 manifest | dataset_manifest.json 生成 | data/dataset/ |

**完了条件**: manifest 付き dataset ディレクトリが存在し、validate が pass。

---

### Week 4–5: U-Net + Augment + Train

**目標**: 少データでも学習が回り、checkpoint が保存される。

| タスク | 詳細 | 成果物 |
|--------|------|--------|
| 4.1 unet.py | U-Net モデル定義 | unet.py |
| 4.2 augment.py | コントラスト、ノイズ、クロップ（マスク同期） | augment.py |
| 4.3 Dataset + DataLoader | manifest 読み込み、リサイズ 512×512 | train.py |
| 4.4 損失関数 | BCE + Dice | compute_loss |
| 4.5 学習ループ | Early Stopping, checkpoint 保存 | train.py |
| 5.1 ハイパーパラメータ調整 | LR, batch, augment 強度 | configs/train.yaml |
| 5.2 評価 | val Dice/IoU 記録 | logs/, TensorBoard |

**完了条件**: val Dice ≥ 0.5（データ量依存、初期目標）、best.pt 保存。

**注意**: 教師信号はマスクのみ。輪郭は学習に含めない。

---

### Week 6: Infer + OpenCV 輪郭

**目標**: 単体画像から輪郭・ラベル・オーバレイを出力。

| タスク | 詳細 | 成果物 |
|--------|------|--------|
| 6.1 infer.py | 前処理 → U-Net → 後処理 | infer.py |
| 6.2 contour_utils.py | findContours, 簡略化, min_area フィルタ | contour_utils.py |
| 6.3 label_rules.py | pattern_detected / no_pattern 判定 | label_rules.py |
| 6.4 overlay 描画 | 輪郭線オーバレイ PNG | draw_overlay |
| 6.5 CLI | 単体/バッチ推論 | run_inference_cli |

**完了条件**: テスト画像で JSON + オーバレイ PNG 出力。api_spec.md レスポンス形式と整合。

---

### Week 7: FastAPI + 結合テスト

**目標**: `/health`, `/predict` が稼働。

| タスク | 詳細 | 成果物 |
|--------|------|--------|
| 7.1 api.py | startup モデルロード、エンドポイント | api.py |
| 7.2 バリデーション | 形式・サイズ・次元チェック | api.py |
| 7.3 エラーハンドリング | api_spec.md エラーコード | api.py |
| 7.4 結合テスト | pytest + httpx AsyncClient | tests/test_api.py |
| 7.5 E2E | 収集→アノテ→学習→API 推論の一連確認 | 手動 or スクリプト |

**完了条件**: `/health` 200、`/predict` が JPG で 200 + 期待 JSON。

---

### Week 8: 受入・ドキュメント整備

**目標**: v1 受入基準を満たし、リリース可能状態。

| タスク | 詳細 | 成果物 |
|--------|------|--------|
| 8.1 README | セットアップ、実行手順 | README.md |
| 8.2 受入テスト | requirements.md 受入基準チェック | チェックリスト |
| 8.3 既知問題整理 | スクレイパー脆弱性、データ量不足等 | docs/ または issue |
| 8.4 コードレビュー | 型ヒント、docstring 確認 | — |

---

## 4. v2 計画（将来・参考）

v1 完了後に着手。v1 パイプラインを変更せず後段追加。

| ステップ | 内容 | 期間目安 |
|----------|------|----------|
| v2-1 | 絵柄タイプの手動ラベリング UI | 1 週 |
| v2-2 | セグメント bbox クロップパイプライン | 1 週 |
| v2-3 | ResNet18 分類器学習 | 2 週 |
| v2-4 | `/predict` レスポンスに pattern_type 追加 | 1 週 |

**v2 でもマルチタスク学習は採用しない**。U-Net と ResNet は別々に学習・推論する。

---

## 5. 初期段階でやらないこと（重要）

以下は v1 スコープ外。**実装を開始しない**。

| 項目 | 理由 |
|------|------|
| マルチタスク学習 | 合意により計画しない。セグメントと分類は独立 |
| SAM ファインチューニング | SAM はアノテーション支援専用 |
| 輪郭の教師信号化 | 輪郭は OpenCV ポストプロセス。モデルはマスクのみ学習 |
| ResNet / 絵柄タイプ分類 | v2 で実施 |
| Web フロントエンド | API のみ提供 |
| ルーブル以外のデータソース | v1 はルーブルに集中 |
| Kubernetes / 本番インフラ | v1 はローカル uvicorn |
| API 認証 | v1 オプション、初期は無し |
| GUI レビュー（必須化） | CUI 優先。GUI は時間があれば |
| 自動ハイパーパラメータ探索 | 手動調整で十分（v1） |
| モデル量子化・ ONNX 変換 | 将来検討 |
| リアルタイム動画推論 | スコープ外 |

---

## 6. マイルストーン

| # | マイルストーン | 時期 | 判定基準 |
|---|----------------|------|----------|
| M1 | データ収集可能 | Week 1 末 | 50+ 画像 + メタデータ |
| M2 | 教師データ確定 | Week 3 末 | accepted 30+、manifest 完成 |
| M3 | モデル学習成功 | Week 5 末 | best.pt、val Dice 記録 |
| M4 | 推論パイプライン完成 | Week 6 末 | CLI で輪郭+ラベル出力 |
| M5 | API 稼働 | Week 7 末 | /predict 200 OK |
| M6 | v1 受入 | Week 8 末 | requirements.md 受入基準全項目 |

---

## 7. リスクと対策

| リスク | 影響 | 対策 |
|--------|------|------|
| ルーブル HTML 変更 | Scraper 停止 | セレクタを config 化、定期確認 |
| 少データ（<30 accepted） | 低精度 | Augment 強化、Early Stopping、データ追加 |
| SAM マスク品質低 | 学習ノイズ | Review で厳選、手動修正 |
| GPU なし | 学習遅延 | 小バッチ、CPU 学習（時間余裕） |
| ライセンス不明画像 | 法的リスク | license メタデータ必須、不明は reject |

---

## 8. 開発順序（依存関係）

```
scraper → annotate → review → dataset_prep
                                    ↓
                              augment → train (unet)
                                    ↓
                                  infer (contour + label)
                                    ↓
                                   api
```

並行可能:
- Week 1 後半: scraper 実行（データ収集）と annotate 実装
- Week 4: augment と unet を並行実装

---

## 9. 品質ゲート

各 Week 末に確認:

- [ ] 型ヒントが public 関数に付与されている
- [ ] 主要関数に日本語 docstring がある
- [ ] 該当モジュールの単体テストが pass
- [ ] data_model.md スキーマに準拠した JSON が生成される
- [ ] ログに処理件数・エラーが記録される

---

## 10. 最初の PR 単位（推奨）

小さな PR でレビューしやすくする:

1. **PR-1**: プロジェクト骨格 + scraper
2. **PR-2**: annotate (SAM)
3. **PR-3**: review + dataset_prep
4. **PR-4**: unet + augment
5. **PR-5**: train
6. **PR-6**: infer + utils
7. **PR-7**: api + tests

---

## 11. 関連ドキュメント

- [requirements.md](./requirements.md)
- [architecture.md](./architecture.md)
- [api_spec.md](./api_spec.md)
- [data_model.md](./data_model.md)
- [module_spec.md](./module_spec.md)
- [design.md](../design.md)（ルート概要）
