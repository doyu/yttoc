# yttoc キャッチアップ・プラン

LLM に作らせた yttoc を、自分の手で tinker して理解するための学習プラン。
コードを総当たりで読むのではなく、**アーティファクト（キャッシュの JSON ファイル）を中心に据え、
1 セッション = 1 モジュールを「自分の手で 1 箇所だけ変えて」理解する。**

## メンタルモデル：アーティファクト駆動パイプライン

YouTube URL を、段階的にキャッシュ済みアーティファクトへ変換する CLI パイプライン。
主要な永続境界はグローバル状態ではなく**ファイル**。ただし `xscript` の `Segment` はファイルに書かず、
後続段へ渡されるメモリ上の中間表現。

```
URL
 │  fetch        ← yt-dlp（唯一の動画 I/O）
 ▼
meta.json + captions.{lang}.srt
 │  xscript      ← SRT をパース（純粋・ネットワークなし）
 ▼
Segment のリスト（メモリ上）
 │  toc          ← LLM 呼び出し①
 ▼
toc.json        ← セクション境界の「権威データ」
 │  summarize    ← LLM 呼び出し②
 ▼
summaries.json  ← toc.json に従属する派生キャッシュ
 │
 ├─ map          ← 複数動画の summaries.json → コースマップ
 └─ ask          ← LLM tool-use で Q&A
```

縦線（fetch→xscript→toc→summarize）が**背骨**。map/ask は summaries.json を消費する**枝**。

### キャッシュレイアウト（段間の「共有メモリ」）

```
~/.cache/yttoc/<video_id>/
  meta.json            # 動画メタ（タイトル・尺・字幕言語…）
  captions.{lang}.srt  # 原語字幕（生データ）
  toc.json             # {sections: [{path,title,start,end}]}
  summaries.json       # 上記 + 各 section の summary/keywords/evidence
```

> まずコードより先にこの 4 ファイルを実物で見ると、プロジェクトの 8 割が分かる。
> モジュールの多くは「このアーティファクトを読む / 作る / 表示する」責務として読める。

## 進め方（依存順に 1 モジュールずつ）

| 回 | モジュール (notebook) | なぜこの順 |
|---|---|---|
| 0 | 教材セットアップ | 短い動画 1 本 + disposable な `learn-yttoc-YYYYMMDD` ブランチ |
| 1 | `nbs/00_core.ipynb` | 全モジュールの「語彙」= 型（Segment / Meta / TocFile） |
| 2 | `nbs/07_cache.ipynb` | ファイル境界（パス・読み書き・atomic write） |
| 3 | `nbs/02_xscript.ipynb` | 純パース。ネットワークなしで壊して学べる |
| 4 | `nbs/01_fetch.ipynb` | URL → キャッシュ（yt-dlp 境界） |
| 5 | `nbs/03_toc.ipynb` | Segment → toc.json（LLM①、最初は cached を読むだけ） |
| 6 | `nbs/04_summarize.ipynb` + `nbs/08_llm.ipynb` | toc → summaries（LLM②） |
| 7 | `nbs/05_map.ipynb` → `nbs/06_ask.ipynb` | 枝。ask は最後（唯一複雑） |

## 1 セッションのハンズオン・ループ（核）

```
1. 実物を見る       ~/.cache/yttoc/<id>/ の該当ファイルを開く
2. scratch で触る    notebook に #| eval: false セルを足して中身を覗く
3. 1 箇所だけ変える  小さな diff（例: format_toc_line の出力を変える）
4. 速く確認         .venv/bin/nbdev-test --path nbs/02_xscript.ipynb
5. 残す/捨てる       scratch を削除するか、test/example セルに昇格
6. 残す前に検証      notebook normalize + .venv/bin/nbdev-prepare + git diff
```

`tinker` 中は狭い notebook test で十分。commit 候補として残す前だけ、export 済み `yttoc/*.py` と
docs index が stale にならないように `nbdev-prepare` まで通す。

### 安全策

- いじるのは `nbs/*.ipynb` のみ。`yttoc/*.py` は生成物（読む用）。
- LLM が絡む toc / summarize は、最初は本物の API を叩かず **cached json を読むセル**から。
- raw scratch は原則 commit しない。残すなら `# Test:` / `# Example:` として読む価値のあるセルへ昇格する。
- LLM への聞き方：「実装するな。**入出力と副作用だけ**説明して」「**3 行で変えられる練習問題**を出して」「私の **diff をレビュー**して」。

### 各モジュールの理解チェック（6 問）

自分の言葉で言えたら、その bit は理解できている：

1. 入力は何か
2. 出力は何か
3. 読む / 書くファイルは何か
4. LLM / network を呼ぶか
5. CLI から呼ばれるか
6. 失敗時に何を壊さない（残す）か

## アウトプット（nbdev 原則どおり notebook 中心）

| 何を | どこに | 役割 |
|---|---|---|
| 短期 scratch | notebook の `#| eval: false` セル | その場の観察用。理解できたら削除 |
| 残す tinker | notebook の `# Test:` / `# Example:` セル | コードの隣にあり CI で生き続ける「動く理解」 |
| 学習プラン | `docs/learning-plan.md`（このファイル） | 追える手順書 |
| onboarding 概観 | `docs/learning-log.md` | 理解が固まった内容を curated にまとめた、将来の読者向け概観 |

> 別建ての「学習ログ markdown」は作らない（nbdev 原則に反し、notebook と二重管理になる）。
> 意味のある tinker 記録だけ notebook のセルに残す。`learning-log.md` はあくまで完成した理解の概観。

### scratch → 残すセルの例

```python
#| eval: false
# Tinker: 一番短い cached 動画を覗く
vid = "..."
root = Path.home() / ".cache" / "yttoc"
segments = parse_xscript(first_srt_path(vid, root))
segments[:5]
```

理解できたら、捨てて昇格：

```python
# Test: parse_xscript が重複した字幕語をドロップする
segs = parse_xscript(_write_srt("..."))
assert [s.text for s in segs] == ["...", "..."]
```
