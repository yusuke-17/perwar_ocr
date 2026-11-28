# Tasks

## 1. 1.3.1 での比較の基準づくり（コードは変えない）

- [x] 1.1 版を替える前に、`uv run prewar check` で NDLOCR-Lite の版が 1.3.1 と表示されることを確かめ、手元の画像 10 枚（1.3.1 導入時の計測と同じもの）を OCR する。使い捨ての計測スクリプトを scratchpad に置き、design D4 の数値（処理時間・列の長さの比の分布・信頼度 0.7 未満の行の数・整形後の字数）を取る。数値が取れ、記録の `meta.json` に版 1.3.1 が残っていることを確認する

## 2. 2.0.0 への更新（`vendor/ndlocr-lite`・`utils/ndlocr_client.py`・`tests/`）

- [x] 2.1 `git -C vendor/ndlocr-lite fetch --depth 1 origin tag 2.0.0` と `checkout 2.0.0` で submodule を替える（design D1）。`git -C vendor/ndlocr-lite describe --tags --exact-match` が `2.0.0` を返し、`src/model/` に design の Context にある 4 つのモデルがあることを確認する
- [x] 2.2 `utils/ndlocr_client.py` のモデル名の定数 4 つを 2.0.0 の名前に替え、コメントの「v1.3.1」を「v2.0.0」に直す（design D2）。`tests/test_ndlocr_client.py` の欠けたモデルのテストのファイル名を新しい名前に直し、`uv run pytest tests/test_ndlocr_client.py` が通ることを確認する
- [x] 2.3 `UpstreamBackend.recognize` が `_run_ocr_on_image_array` に `text_transform` を渡さないことを、偽の `ocr` モジュールを差し込んだ単体テストで確かめる（design D3。仕様「NDLOCR-Lite の異体字包摂を使わない」）。`UpstreamBackend` の docstring に、2.0.0 の `text_transform` を使わない理由（`survey/ndlocr-lite-v2-survey.md` への参照）を 1〜2 行で足す。テストが通ることと、試しに `text_transform=` を渡すように書き換えるとテストが落ちることを確認する
- [x] 2.4 テスト中の例としての版「1.3.1」（`tests/test_ndlocr_client.py`・`tests/test_ocr_pipeline.py`・`tests/test_ocr_batch.py`・`tests/test_setup_check.py`）は、版の値に意味が無い箇所なので変えない。仕様のシナリオ「版を上げる前の記録はそのまま」を、`tests/test_ocr_pipeline.py` で、版 1.3.1 の記録を保存したあとに版 2.0.0 の偽クライアントで別の記録を保存し、前の `meta.json` の版が 1.3.1 のまま・新しい記録が 2.0.0 になることで確認する
- [x] 2.5 `uv run pytest tests/test_ndlocr_upstream.py` が skip されずに通る（2.0.0 の本物で `json_lines` の形が前提どおり）ことと、`uv run prewar check` で版 2.0.0 が表示されることを確認する

- [x] 2.6 `UpstreamBackend.load_models` を 100 字用のモデルだけを読み込む形にし、`recognize` で 3 つの認識モデルの引数すべてに同じモデルを渡す（design D5。仕様「NDLOCR-Lite で長い列を最後まで読む」）。30 字用・50 字用のモデル名の定数を消し、`REQUIRED_FILES` から外す。偽の `ocr` モジュールの単体テストで、`get_recognizer` が 1 回だけ呼ばれることと、`_run_ocr_on_image_array` に渡る 3 つの認識モデルが同じものであることを確認する。`uv run pytest tests/test_ndlocr_client.py tests/test_ndlocr_upstream.py` が通ることを確認する

## 3. 2.0.0 での比較と判断

- [x] 3.1 1.1 と同じ 10 枚を 2.0.0（2.6 の後）で OCR し、同じスクリプトで数値を取る。1.1 と比べ、本文の列が 0.9 以上・段落の終わりと見出しが 0.9 未満に収まること、低信頼度の行の数、列の長さに比べて字が少ない列の数、旧字体の数が減っていないことを確認する。前提が崩れていたらここで止めて相談する（design D4）。字が違う箇所のどちらが正しいかは、本文を外部に出さないよう、利用者が手元で `prewar diff` などを使って目視する（任意。結果は数値で design に残す）
- [x] 3.2 1.1・3.1 の数値（本文は書かない）と Ollama 等に依らない計測手順を、`design.md` の末尾（「## 計測結果」）に書く。比較のために作った記録（`prewar clean` などで）と、使い捨てのスクリプト・出力を削除し、`library/` に残っていないことを確認する

## 4. 文書の更新

- [x] 4.1 `README.md` の版の記述（「タグ 1.3.1 に固定」「v1.3.1 を使用」「v1.3.1 の CLI の既定値」）を 2.0.0 に直し、「NDLOCR-Lite の版を上げるとき」に、2.0.0 の異体字包摂は使わないこと（理由は survey へのリンク）を 1〜2 行で足す。`git grep -n "1\.3\.1" README.md` で残りが無いことを確認する
- [x] 4.2 `CLAUDE.md` の「タグ 1.3.1」と、`openspec/config.yaml` の context を直す。config の「NDLOCR ver.2 等の GPU 前提ツール」は別製品の話だと分かるよう「NDLOCR（Lite ではない）ver.2」のように書き分ける。`openspec validate ndlocr-lite-v2` が通ることを確認する
- [x] 4.3 `plan/improvement-ideas.md` に、NDL の変換表から正しく新字体にする対応を人が選んで senzen_word の旧字体の表を補う案（`survey/ndlocr-lite-v2-survey.md` の第 4・6 節、既存の監査ツール `pkg/senzen_word/tools/audit_kanji_table.py` を使う）と、縦中横の判定を試す案（design の Open Questions）を足す。`PROGRESS.md` に今回の更新を 1 行で足す

## 5. 全体の確認

- [x] 5.1 `uv run pytest tests/ pkg/` が全件通ることと、submodule を取得していない環境を想定した skip のテスト（`tests/test_ndlocr_upstream.py` の `test_skip_when_not_fetched`）が通ることを確認する

## Workflow follow-up

- 親リポジトリで submodule の参照（`vendor/ndlocr-lite`）と変更をコミットする
- `/opsx:archive` で仕様を `openspec/specs/ocr-engine/spec.md` に統合する
