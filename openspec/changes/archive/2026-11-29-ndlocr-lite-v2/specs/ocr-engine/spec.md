# Spec Delta

## ADDED Requirements

### Requirement: NDLOCR-Lite の異体字包摂を使わない
システムは NDLOCR-Lite の異体字包摂（認識した文字を代表字へ寄せる変換）を有効にしてはならない（MUST NOT）。
NDLOCR-Lite が認識した旧字体・異体字は、そのまま OCR の結果として後段の正規化に渡さなければならない（SHALL）。
旧字体から新字体への変換は、正規化（senzen_word）だけが行う。

#### Scenario: 旧字体が OCR の結果に残る
- **WHEN** NDLOCR-Lite が縦書きの公文書から「國」「會」「條」を含む列を読む
- **THEN** OCR の結果（原文）には「國」「會」「條」がそのまま残り、正規化の後の本文で「国」「会」「条」になる

#### Scenario: 現代でも使う字が別の字に寄せられない
- **WHEN** NDLOCR-Lite が「埼玉縣」「協會」「牛肉」「北斗」を含むカタカナ文語の本文を読む
- **THEN** OCR の結果に「崎玉」「叶会」「牛宍」「北闘」は現れず、認識した字のまま残る

### Requirement: NDLOCR-Lite で長い列を最後まで読む
システムは NDLOCR-Lite で、列の字数の見込みによって認識を短く打ち切ってはならない（MUST NOT）。
どの列も、ページで最も長い列を読み切れる認識の仕方で読まなければならない（SHALL）。

#### Scenario: 本文の長い列の後半が欠けない
- **WHEN** 旧字体・カタカナ文語の縦書きの公文書で、1 列に 30 字を超える本文が詰まった列がある
- **THEN** その列は最後の字まで OCR の結果に入り、前半だけで終わらない

#### Scenario: 短い列は短いまま
- **WHEN** 同じページに、2 字の横書きのページ番号や短い見出しの列がある
- **THEN** それらの列は字を足されずに、見えている字だけが OCR の結果に入る

## MODIFIED Requirements

### Requirement: 使ったエンジンの記録
システムは記録のメタ情報に、OCR に使ったエンジンの名前を残さなければならない（SHALL）。
NDLOCR-Lite を使ったときはその版も残し、版が取得できないときは不明と残さなければならない（MUST）。
NDLOCR-Lite の版を上げても、上げる前に保存した記録の版を書き換えてはならない（MUST NOT）。

#### Scenario: NDLOCR-Lite の版が残る
- **WHEN** NDLOCR-Lite v2.0.0 で OCR した記録を保存する
- **THEN** メタ情報にエンジン名 NDLOCR-Lite と版 2.0.0 が残る

#### Scenario: 版を上げる前の記録はそのまま
- **WHEN** NDLOCR-Lite v1.3.1 で OCR して保存した記録がある状態で、v2.0.0 に上げて別の資料を OCR する
- **THEN** 前の記録のメタ情報は版 1.3.1 のまま残り、新しい記録には版 2.0.0 が残る
