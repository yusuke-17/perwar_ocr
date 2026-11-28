# Proposal

## Why

国立国会図書館が 2026-11-24 に NDLOCR-Lite ver.2（タグ `2.0.0`）を公開した。認識モデルと検出モデルが学習し直されており、
既定の OCR エンジンを 1.3.1 のままにしておく理由はない。一方、ver.2 の目玉の「異体字包摂」は、検索用に文字を代表字へ寄せる表で、
本文に当てると「牛肉→牛宍」「埼玉→崎玉」「協會→叶会」のような誤変換が出る（`survey/ndlocr-lite-v2-survey.md`）。
版を上げるこの機会に、この機能を使わないことを仕様に書いておく。

## What Changes

- submodule `vendor/ndlocr-lite` の参照をタグ `1.3.1` から `2.0.0` に替える
- `utils/ndlocr_client.py` が読むモデルのファイル名を 2.0.0 のもの（末尾 `-261124`）に替える
- NDLOCR-Lite の異体字包摂（`text_transform` に `apply_character_inclusion` を渡す仕組み）を使わないことを仕様に明記し、テストで守る。
  旧字体→新字体の変換はこれまでどおり後段の senzen_word が担う
- すべての列を 100 字用の認識モデルで読む。上流の既定（予想字数で 30・50・100 字用のモデルを段階的に使い分ける）のままだと、
  2.0.0 では長い列の後半を高い信頼度のまま読み落とす（手元 10 枚で疑わしい列が 1.3.1 の 3 本から 9 本に増えた）。
  100 字用だけなら 2 本（もともと字が少ない列）に減り、1.3.1 で読み落としていた字も読める。1 枚あたり約 0.16 秒遅くなる
- 2.0.0 の新機能のうち、表の構造化・テキストデイジー出力・縦中横の判定は使わない（呼び出し方は今と同じ）
- 版を上げた記録の扱い: これから OCR する記録には版 `2.0.0` が残る。既存の記録（`1.3.1`）は読み直さず、そのまま残す
- 手元の画像で 1.3.1 と 2.0.0 の読み取り結果を比べ、整形の前提（列の長さの 9 割で改行する判定など）が崩れていないことを確かめる
- README・CLAUDE.md・`openspec/config.yaml` の版の記述を更新する

## Capabilities

### New Capabilities

（なし）

### Modified Capabilities

- `ocr-engine`: 「NDLOCR-Lite の出力の整形」に、上流の異体字包摂を使わないことを加える。「使ったエンジンの記録」の例を 2.0.0 に替え、
  版を上げる前の記録の版がそのまま残ることを加える

## Impact

- コード: `utils/ndlocr_client.py`（モデル名の定数、`UpstreamBackend` の docstring）
- submodule: `vendor/ndlocr-lite`（`.gitmodules` は変わらない。参照するコミットだけが変わる）。表構造推定モデル（約 28MB）が増える
- テスト: `tests/test_ndlocr_client.py`（モデル名・異体字包摂を渡さないこと）、`tests/test_ndlocr_upstream.py`（2.0.0 で通ること）
- 依存パッケージ: 変更なし（2.0.0 が要る lxml 6.1.3・pillow 13.0.0・onnxruntime 1.23.2 は `pyproject.toml` の下限で満たしている）
- 索引: 変更なし（`INDEX_SCHEMA_VERSION` は上げない。正規化と索引の作り方は変わらない）
- 文書: README（版の記述・更新手順）、CLAUDE.md、`openspec/config.yaml`、PROGRESS.md
- 名前の混同に注意: `openspec/config.yaml` と CLAUDE.md の「NDLOCR ver.2 は GPU 前提で使えない」は、別製品の NDLOCR（Lite ではない）の話。
  NDLOCR-Lite 2.0.0 は CPU で動く
