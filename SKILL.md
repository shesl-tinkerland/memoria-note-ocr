---
name: memoria-note-ocr
description: >
  手書きノートのスキャン画像やPDFをObsidian向けMarkdownに変換する。
  Gemini APIを使い、見出し・箇条書き・図解の構造をOCRで認識し、
  YAML frontmatter付きのMarkdownファイルを生成する。
  SHINPI-e5r/Memoria-Note (MIT) に基づく。
---

# Memoria-Note — 手書きノート → Obsidian Markdown 変換

手書きノートのスキャン画像・PDFをアップロードすると、Gemini Vision APIで
OCR＋構造解析を行い、Obsidian vaultへそのまま配置できるMarkdownファイルを
生成します。

**出典**

- 元記事: https://note.com/shinpi_e5r/n/nffab17580d70
- 元リポジトリ: https://github.com/SHINPI-e5r/Memoria-Note
- ライセンス: MIT

## 入力

| 入力 | 必須 | 説明 |
|---|---|---|
| スキャン画像/PDF | はい | PNG, JPG, JPEG, WEBP, またはPDFの手書きノートスキャン |
| 出力形式の指定 | いいえ | Mermaid図解の有無、frontmatterに含めるタグ等 |
| 日付処理の方針 | いいえ | 本文先頭に日付がある場合のファイル名規則の説明 |

## ワークフロー

1. **スキャン読み取り** — アップロードされた画像・PDFを受け取り、
   対応フォーマット（PNG/JPG/JPEG/WEBP/PDF）であることを確認する。

2. **OCR＋構造化** — 以下のルールに従ってOCR結果を構造化Markdownに変換する:
   - 読み取れる文字はすべて書き起こす
   - 文字の大きさやインデントから見出し階層を判定し `##`/`###`/`-` に変換
   - 読めない文字は推測せず `[?]` とマークする
   - 矢印フロー図やフローチャートはMermaid記法に変換を試みる
   - マインドマップ的構造は箇条書きの階層で表現する
   - 日付表記があれば正確に書き起こす

3. **AI校正コメント** — 読み取りに自信がない箇所を `## AI校正コメント`
   セクションに箇条書きで集約する。

4. **Markdownファイル生成** — 以下の要素を含むMarkdownを出力する:
   - YAML frontmatter（created, source, ocr_engine, scan_file, tags）
   - 構造化された本文
   - 元スキャンファイルへのソースリンク（末尾）

5. **ファイル名決定** — OCR結果に基づき命名規則を適用する:
   - 本文先頭に日付がある場合: `{日付}_ScannedNotes.md`
   - 日付がない場合: `_{スキャン日付}_scan_{時刻}.md`
   - フォールバック: `_{元ファイル名}_scan.md`

## 出力

以下の形式のMarkdownテキストを返す:

```markdown
---
created: "2026-04-16T18:46"
source: "sample.pdf"
ocr_engine: "gemini-2.5-flash"
scan_file: "/path/to/archive/sample.pdf"
tags:
  - handwritten-note
---

（OCR＋構造化された本文）

## AI校正コメント
- 「○○」の読み取りに自信がありません

---
source: [sample.pdf](file:///path/to/archive/sample.pdf)
```

## 制約

- PNG, JPG, JPEG, WEBP, PDF のみ対応。他の形式は明確なメッセージで拒否する。
- 手書き日本語を主な対象とするが、他言語の手書き文字にも対応を試みる。
- 複雑すぎる図解はMermaidに無理に変換せず、テキストで説明に切り替える。
- 不明文字は推測で補完せず `[?]` マークで正直に示す。
- frontmatterのscan_fileパスはバックスラッシュをスラッシュに統一する。
