---
type: source
created: 2026-12-11
updated: 2026-12-11
tags: [技術, LLM, AIエージェント, Langfuse, オブザーバビリティ]
sources: ["raw/langfuse.com What does a good trace look like (2026-12-11取得).md"]
---

# What does a good trace look like (Langfuse)

> [!abstract] ひとことで
> AI アプリの動きの記録(トレース)を、原因探しがしやすく、自動採点や集計が壊れない形で残すためのコツ集。柱は3つで、1回の作業を1まとまりにする、AI への問い合わせを1回ずつ分けて残す、名前を決めたら変えない。

```mermaid
flowchart TB
  S["① セッション<br>会話全体"] --> T1["② トレース<br>1回のやりとり"]
  S --> T2["② トレース"]
  T1 --> AG["③ agent / span"]
  AG --> G1["generation"]
  AG --> TL["tool"]
  AG --> G2["generation"]
  G1 -.->|"名前・入出力・付加情報"| E["④ 自動採点・集計・比較実験"]
```

## ⓪ このソースについて

**一行で**: Langfuse 公式ドキュメントの1ページ(日付表記なし)。記録を取り始めた人向けに「うまく取れているか」の見方を説く。

**説明** — Langfuse の機能を前提にしているが、中身の多くは他の道具でも通じる記録の設計論である。取得元: https://langfuse.com/docs/observability/best-practices

## ① 記録の形が大事な理由

**一行で**: 自動採点・集計画面・比較実験が、記録の名前と入出力の上に乗っているから。

> [!example]- 場面(創作)
> 記録は画面に出ているから大丈夫だろう、と思っていた。ところが自動採点を設定しようとしたら、採点したい段を名前で選べなかった。

**説明** — AI に採点させる仕組み(LLM-as-a-judge)は段の名前と種類で対象を選んで入出力を読み、集計画面は名前で絞り込み、比較実験は入出力を回ごとに並べる [T1]。原典は「見た目の問題ではない」とし、形が整っていれば今日の原因探しが速くなり、名前と入出力が安定していれば、アプリを変えても採点や集計が動き続けるという [T2]。

| # | 原典の記述 | 確度 |
|---|---|---|
| T1 | LLM-as-a-judge evaluators は observation を name と type で対象にし、input / output を読む。Dashboards は trace / observation の name で絞り込み・集計。Dataset experiments は trace の input / output を run 間で比較。tracing table の saved views は name と attributes を参照 | 原典の記載 |
| T2 | "Trace structure is not just cosmetic"。stable names と meaningful input/output が evaluators・dashboards・experiments を動かし続ける | 原典の記載 |

## ② 記録のまとめ方の単位

**一行で**: 段(observation)→ 1回分の作業(trace)→ 会話全体(session)の3段の入れ子。

> [!example]- 場面(創作)
> チャットボットの会話をまるごと1つの記録にしたら、100往復ぶんに膨らみ、開くだけで時間がかかるようになった。

**説明** — 1つの段の記録(観測。observation)を、`trace_id` で1回分の作業の記録(トレース)に束ね、`session_id` でさらに会話全体(セッション)に束ねる [T3]。トレース1つの目安は、チャットの1往復、エージェントの1回の実行、資料1件の取り込み処理1回である [T4]。チャットなら1往復を1トレース・1会話を1セッションにする。会話がいつ終わるかは前もって分からず、1往復ずつなら小さく見やすいためである [T5]。

| # | 原典の記述 | 確度 |
|---|---|---|
| T3 | data model は3段: observations(individual steps)→ `trace_id` で traces → `session_id` で sessions | 原典の記載 |
| T4 | trace = one self-contained unit of work。例: one chatbot turn / one agent run / one pipeline execution(chunked・embedded・stored) | 原典の記載 |
| T5 | multi-turn conversation や、最終報告に流れ込む複数の agent run は session で束ねる。chatbot は one trace per turn・one session per conversation(終わりが事前に不明、per-turn だと trace が小さく session view で追いやすい) | 原典の記載 |

## ③ 記録の木の点検

**一行で**: 正しい種類・正しい入れ子・思考過程・雑音の4点を見る。

> [!example]- 場面(創作)
> 問題の1件を開くと、処理の段階が枝分かれした木が出た。だが「AI への依頼」と「検索ツールの呼び出し」が同じ見た目で並び、どれがどれか分からない。費用の欄も空だった。

**説明** — まず各段の種類(observation type)を見る。AI への問い合わせを `generation` にしないと、費用や使ったモデル名が記録されない [T6]。道具の呼び出しは `tool` にすると、採点の対象として絞り込める [T7]。次に入れ子を見る。道具の呼び出しは、それを頼んだ問い合わせの兄弟として、手順を取り仕切る親の下に置く [T8]。そのうえで、推論型の AI が答える前に出す思考(thinking)が各問い合わせに残っているか [T9]、通信やデータベースの細かい段が木を汚していないか [T10] を見る。

| # | 原典の記述 | 確度 |
|---|---|---|
| T6 | LLM call → `generation`。cost・token usage・model information を持てる。trace の messages を作るのは generation だけ | 原典の記載(should) |
| T7 | tool call → `tool`。LLM-as-a-judge 評価器作成時に tool observations で絞り込める。framework integrations は通常自動で付ける。手動計装は `as_type`(Python)/ `asType`(JS/TS) | 原典の記載 |
| T8 | tool call は、その step を統括する `agent` または `span` observation の下に、要求した `generation` の sibling として置く。trace root に dangling させない | 原典の記載(should) |
| T9 | thinking(= reasoning)を各 `generation` に "always capture"。特定の tool / endpoint を呼んだ理由のデバッグに instrumental | 原典の記載(always) |
| T10 | HTTP observations、database queries、framework internals は clutter を足すことが多い(often)→ filter out できる | 原典の記載 |

## ④ エージェントの繰り返しの記録

**一行で**: 繰り返し全体を1つの記録で包まず、AI への問い合わせ1回ごとに `generation` を残し、道具の呼び出しと交互に並べる。

> [!example]- 場面(創作)
> エージェントの1回の実行に5ドルかかった。どの段で費用が膨らんだのか知りたいのに、記録には合計額と最後の答えしかない。

**説明** — 全体を1つで包むと、見えるのは合計の費用と最後の答えだけになる [T11]。道具の結果を受けて毎回何を決めたか、なぜそう決めたか、どの道具の結果が AI の一度に読める量の上限(コンテキストウィンドウ)を食いつぶしたかが追えなくなる。最後の点は費用を下げるときに効く [T12]。

| # | 原典の記述 | 確度 |
|---|---|---|
| T11 | "Beware of aggregating LLM calls." agent loop の各 model invocation を `generation` にし、要求した `tool` と interleave。ループ全体を最終出力だけ記録する1つの親 generation で包むのは避ける(avoid)。包むと見えるのは aggregated cost と final output のみ | 原典の記載(avoid) |
| T12 | 包むと不可能になること: 各 tool result の後に agent が何を決めたか / 各判断の thinking / どの tool call が context window を blow up したか(cost 最適化に有用) | 原典の記載 |

## ⑤ 名前の付け方

**一行で**: 名前は外から呼ばれる窓口(API)と同じに扱い、決めたら変えない。

> [!example]- 場面(創作)
> 先月作った自動採点が、ある日から点数を出さなくなった。調べると、AI のモデルを替えたときに、段の名前 `gpt-4o-call` も一緒に変えていた。

**説明** — 名前を変えると、それを指していた採点・集計・保存済みの絞り込みが、エラーも出さずに黙って外れるからである [T13]。名前は動詞から始めると、記録の木がそのまま「何をしたか」の説明として読める [T14]。実行ごとに変わる値を名前に入れると束ねて数えられなくなるので、その値は付加情報(metadata)へ回す [T15]。使った AI の名前も入れない。AI を替えた瞬間に全部が壊れ、AI の名前は別の欄にあるためである [T16]。

| # | 原典の記述 | 確度 |
|---|---|---|
| T13 | "treat them like an API": 名前が変わると evaluators・dashboard queries・saved filters が silently stop matching | 原典の記載 |
| T14 | Use active language, verb first: `classify-intent`、`retrieve-context`、`generate-response`、`summarize-results` | 原典の記載 |
| T15 | Keep dynamic values out of names: `process-order`(× `process-order-8945`、× `generate-response-retry-2`)。run 固有の値は metadata へ。OpenTelemetry が span 名に推奨する low-cardinality rule と同じ | 原典の記載 |
| T16 | AI モデル名(`gpt-4o`、`claude-sonnet`)で名付けない。model は `generation` の別 attribute | 原典の記載 |

## ⑥ 入力と出力の中身

**一行で**: 見る人がひと目で判断できるもの(チャットなら利用者の発言と AI の返答)を入れる。

> [!example]- 場面(創作)
> 一覧画面の入力欄に、関数の引数の JSON がずらりと並んでいる。利用者が何を聞いたのか、一目では分からない。

**説明** — 一番上の段(root observation)が特に大事で、トレース全体の入出力はここから取られ、一覧表・採点・比較実験がこれを読む [T17]。関数の引数の生データは入れず、付加情報へ回す。入力も出力もない段は、そもそも要るのかを疑う [T18]。よく見る段には、ひと目で判断するには何が要るかを考えて特に手をかける [T19]。

| # | 原典の記述 | 確度 |
|---|---|---|
| T17 | trace-level input / output は root observation から derive。tracing table に表示、evaluators が読み、dataset experiments が run 間比較。raw JSON の関数引数ではなく reviewer が一目で要るもの。raw payload は metadata へ | 原典の記載 |
| T18 | operations は input と/または output を持つことを推奨(recommended)。どちらもない observation は不要か疑う | 原典の記載(recommended) |
| T19 | generation の典型: chatbot = user message / assistant response、RAG = user query / generated answer、classification = 分類する text / predicted label。role-labeled messages で表示されない場合は supported message format を確認 | 原典の記載 |

## ⑦ 付けておくとよい属性

**一行で**: 付加情報・費用の3点・環境・利用者 ID・会話 ID の5つと、タグとスコアの使い分け。

> [!example]- 場面(創作)
> 「どの顧客が一番お金を使っているか」と聞かれたが、記録に顧客を見分ける手がかりがない。しかもテスト中の記録が本番の集計に混ざっていた。

**説明** — 付加情報(metadata)には、採点に使う正解、社内の依頼番号やアプリの版、検索の出どころ、生データ、人が確認するときの手がかりを入れる [T20]。費用を出すには `generation` に AI の名前・使用量・(任意で)費用を入れ、名前が料金表と一致している必要がある [T21]。本番・検証・開発の環境を分け [T22]、利用者 ID で「誰に一番お金がかかっているか」に答えられるようにする [T23]。会話を1つにつなげて見るには、全トレースに同じ会話 ID を付け、各問い合わせの入力にそれまでの会話をそのまま含める [T24]。後から決まるラベルは、作成時にしか付けられないタグではなく点数(スコア)で付ける [T25]。

| # | 原典の記述 | 確度 |
|---|---|---|
| T20 | metadata の例: Evaluation context(ground truth・expected behavior。evaluator の variable mapping で参照可)、Request context(internal request IDs・API route・app version・experiment variant・feature flags)、Retrieval context(data source・chunk 数・index)、Raw payloads、Annotation context。UI で metadata key により絞り込み可 | 原典の記載 |
| T21 | generation に Model name(model pricing table で価格を引く。不一致だと自動計算不可)、Usage details(input・output・任意で cached tokens)、Cost details(任意。独自の価格契約で上書き) | 原典の記載 |
| T22 | environment 属性(`production`・`staging`・`development`)でテストの trace が本番の dashboards・evaluations を汚さない | 原典の記載 |
| T23 | user ID で per-user views: 誰が最も費用がかかるか、品質は利用者でどう違うか、特定の利用者の使い方 | 原典の記載 |
| T24 | session: 全 trace に同じ `session_id` / `sessionId`。各 generation の input に過去の messages を role 付き(`system`・`user`・`assistant`・`tool`)で繰り返す。system messages だけでは turns はつながらない。tool call には一意の ID を付け、結果にも同じ ID。単発の要求・応答なら session は不要なことが多い | 原典の記載 |
| T25 | named attributes(workflow・customer ID・experiment variant)は metadata、少数の独立したラベルは tags。tags は immutable で作成時に設定。後で決まるもの(LLM-as-a-judge の結果など)は scores。prompt を Langfuse で管理していれば generation に link して版ごとの指標を比較できる | 原典の記載 |
| T26 | multi-modal: 利用者の画像は generation input の `user` message に、モデル生成の画像は output に。supported content part か Langfuse media reference を使う | 原典の記載 |

## ⑧ Wiki とのつながり

**一行で**: [[LLMオブザーバビリティ(トレースと評価)]] の、記録する側の中身にあたる。製品は [[Langfuse]]。

**説明** — 「名前を窓口と同じに扱い、変えない」[T13] は、[[深いモジュール設計(Deep Modules)]] の、外から見える窓口を小さく安定させる考え方と通じる(出典外の対応づけ)。
