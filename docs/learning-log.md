# yttoc Onboarding Overview

> このファイルは将来の読者向けの **curated な概観**（onboarding ドキュメント）。
> 日々の生の tinker 記録は notebook のセルに残す（[`docs/learning-plan.md`](learning-plan.md) のアウトプット方針を参照）。
> ここには、理解が固まった内容だけを自分の言葉で書き足していく。最初は空欄でよい。

## 1 行で

yttoc は YouTube URL を、LLM を使って段階的に JSON アーティファクトへ変換する CLI パイプライン。
各段は前段が書いたファイルを読み、次のファイルを書く。

## アーティファクト・パイプライン

```
URL → fetch → meta.json + captions.srt → xscript → Segment[] →
toc → toc.json → summarize → summaries.json → {map, ask}
```

```
~/.cache/yttoc/<video_id>/
  meta.json            # 動画メタ
  captions.{lang}.srt  # 原語字幕（生データ）
  toc.json             # セクション境界の権威データ
  summaries.json       # toc に従属する派生（summary/keywords/evidence）
```

## モジュール早見表

| module (notebook) | 入力 | 出力 | 読む/書くファイル | LLM/net | CLI |
|---|---|---|---|---|---|
| core (`00_core`)        | — | 型・フォーマッタ | — | — | — |
| cache (`07_cache`)      | video_id | パス・モデル | 全 json を read/write | — | — |
| fetch (`01_fetch`)      | URL | video_id | meta.json, captions.srt を書く | yt-dlp | `yttoc-fetch` / `yttoc-list` |
| xscript (`02_xscript`)  | SRT path | `Segment[]` | captions.srt を読む | — | `yttoc-raw` / `yttoc-txt` |
| toc (`03_toc`)          | Segment[] | toc.json | toc.json を書く | OpenAI① | `yttoc-toc` |
| summarize (`04_summarize`) | toc.json | summaries.json | summaries.json を書く | OpenAI② | `yttoc-sum` |
| llm (`08_llm`)          | prompt + Model | parsed Model | — | OpenAI | — |
| map (`05_map`)          | summaries.json×N | Markdown | 読むだけ | — | `yttoc-map` |
| ask (`06_ask`)          | 質問 + ids | 回答 + 引用 | summaries / xscript を読む | OpenAI(loop) | `yttoc-ask` |

依存グラフは acyclic：`core ← cache ← {fetch, xscript, toc, summarize, map, ask}`。

## モジュール別ノート（理解が固まったら自分の言葉で）

各モジュールについて 6 問（入力 / 出力 / 読み書きファイル / LLM・network / CLI / 失敗時に壊さないもの）を埋める。

### core
_(まだ書いていない)_

### cache
_(まだ書いていない)_

### xscript
_(まだ書いていない)_

### fetch
_(まだ書いていない)_

### toc
_(まだ書いていない)_

### summarize / llm
_(まだ書いていない)_

### map
_(まだ書いていない)_

### ask
_(まだ書いていない)_
