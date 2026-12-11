---
type: concept
created: 2026-12-11
updated: 2026-12-11
tags: [技術, LLM, AIエージェント, オブザーバビリティ, 評価]
sources: ["raw/langfuse.com トップページ (2026-12-11取得).md", "raw/langfuse.com What does a good trace look like (2026-12-11取得).md", "raw/langfuse.com Evaluation Core Concepts (2026-12-11取得).md", "raw/blog.langchain.com Building LangGraph (2026-12-04取得).md"]
---

# LLMオブザーバビリティ(トレースと評価)

> [!abstract] ひとことで
> AI を組み込んだアプリが中で何をしたかを後からたどれるよう書き留め(トレース)、その記録に点数を付け(評価)、直す、を回し続けること。普通のソフトの監視と違うのは、答えが毎回ぶれることと、1段ごとに長い文章が出入りすること。

```mermaid
flowchart LR
  A["① アプリを動かす"] --> B["② 1段ずつ<br>書き留める"]
  B --> C["③ 記録に<br>点数を付ける"]
  C -->|"見落とし"| E["④ 試験問題を<br>増やす"]
  E --> D["⑤ 直して<br>試験で比べる"]
  C --> D
  D --> A
```

## ① 専用の記録が要る理由

**一行で**: 答えがぶれ、1段の中身が長い文章なので、「動いたか」だけでなく「何を読んで何と答えたか」まで残さないと直せない。

> [!example]- 場面(創作)
> ログは全部取っているはずなのに、AI がなぜその答えを出したのかは、どのログを見ても分からない。

**説明** — 中で起きていることを外から見えるようにする性質を、可観測性(オブザーバビリティ)と呼ぶ。本ページはその AI 版である。エージェント(AI が自分で手順を進めて作業する仕組み)の部品集の開発元は、答えがぶれることへの備えとして「中で何が起きたかを記録する」機能を挙げた。開発中のテストでは使われ方を想定しきれないためである [O1]。記録の道具の開発元は、AI の記録は1段ごとの入出力が大きく、小さな記録を大量にさばく従来の監視ではさばけないという [O2]。

| # | 記述(出典) | 確度 |
|---|---|---|
| O1 | エージェントの3つの困りごと(遅い・失敗しやすい・ぶれる)のうち「ぶれる」への備えが「途中で止めて人の確認」と「中で何が起きたかを記録」([[Building LangGraph (LangChain 2025)]]) | 開発元の主張 |
| O2 | "Traditional observability handles many small spans. LLM systems ... every step carries rich, verbose I/O that legacy platforms cannot handle at scale."([[Langfuse トップページ]] L11) | 開発元の主張 |

## ② 記録の単位

**一行で**: 段(observation)→ 1回分の作業(trace)→ 会話全体(session)の3段で書き留め、AI への問い合わせは1回ずつ別の段にする。

> [!example]- 場面(創作)
> 記録は取れたが、1回のやりとりと会話全体の区別がなく、どこからどこまでを見ればいいのか分からない。

**説明** — チャットなら、1往復が1トレース、1会話が1セッションである [O3]。エージェントの繰り返しを1つの記録で包むと、毎回何を決めたか、どこで費用がかさんだかが見えなくなるので、問い合わせ1回ごとに `generation` を残して道具の呼び出しと交互に並べる [O4]。

| # | 記述(出典) | 確度 |
|---|---|---|
| O3 | observations → `trace_id` で traces → `session_id` で sessions。chatbot は one trace per turn・one session per conversation([[What does a good trace look like (Langfuse)]] T3〜T5) | 原典の記載 |
| O4 | agent loop を1つの親 generation で包むのは avoid。包むと見えるのは aggregated cost と final output のみ(同 T11・T12) | 原典の記載(avoid) |

## ③ 点数の付け方

**一行で**: AI に採点させる・プログラムで判定する・人が見るのどれでもよく、結果はすべて「スコア」の形で残す。

> [!example]- 場面(創作)
> 「良くなった気がする」以上のことが言えない。品質を数字で示してほしいと言われた。

**説明** — AI に採点させる方式(LLM-as-a-Judge)は主観的な評価を大量にこなせ、答えが1つに決まる検査はプログラムで、正解データ作りは人が担う [O5]。結果は名前・値・型を持つスコアとして、段・トレース・会話・実験の回に付ける [O6]。

| # | 記述(出典) | 確度 |
|---|---|---|
| O5 | 評価方法6種(LLM-as-a-Judge・Decision-model evaluator・Code evaluators・Scores via UI・Annotation Queues・Scores via API/SDK)([[Evaluation Core Concepts (Langfuse)]] E9) | 原典の記載 |
| O6 | Score: name・value・data type(NUMERIC・CATEGORICAL・BOOLEAN・TEXT)。traces・observations・sessions・dataset runs に付く(同 E7・E8) | 原典の記載 |

## ④ 改善のつなげ方

**一行で**: 出荷前の試験(オフライン評価)と本番の見張り(オンライン評価)を往復させ、本番で見つけた失敗を試験問題(dataset)に足す。

> [!example]- 場面(創作)
> 本番で見つけた失敗を直したのに、翌月、同じ失敗が戻ってきた。

**説明** — 出荷前は試験問題に新しい指示文や AI を当てて前の版と点数を比べ、本番では届いた記録を条件と抜き取る割合で選んで採点する [O7]。本番で見つけた想定外の失敗を試験問題に足すことで、試験問題が少しずつ現実の利用に近づく [O8]。

| # | 記述(出典) | 確度 |
|---|---|---|
| O7 | offline = fixed dataset で experiment、online = rule(filters・sampling rate)で live traces を evaluator が採点([[Evaluation Core Concepts (Langfuse)]] E2・E3・E11) | 原典の記載 |
| O8 | dataset は "a couple of examples" から "a diverse, representative set of real-world test cases" へ育つ(同 E6) | 原典の記載 |

## ⑤ 気をつけること

**一行で**: 記録の形が採点と集計の土台になる。名前を変えない、入出力を見る人向けにする、AI の採点そのものを疑う。

> [!example]- 場面(創作)
> AI に採点させたら、どの答えにも高得点が付いた。

**説明** — 採点や集計は段の名前で対象を選ぶので、名前を変えると黙って外れる [O9]。一番上の段の入出力は一覧・採点・比較で読まれるので、見る人が一目で判断できるものにし、生データは付加情報へ回す [O10]。AI は聞き方に合わせて評価を曲げることがある([[迎合(Sycophancy)]])ので、採点役の AI の点数も人の判断と突き合わせて確かめる [O11]。

| # | 記述(出典) | 確度 |
|---|---|---|
| O9 | 名前は "treat them like an API"(silently stop matching)([[What does a good trace look like (Langfuse)]] T13) | 原典の記載 |
| O10 | trace-level input / output は root observation から derive。raw payload は metadata へ(同 T17) | 原典の記載 |
| O11 | 新しい評価方法は Score Analytics で sense-check([[Evaluation Core Concepts (Langfuse)]] E10)。迎合との結びつけは出典外の注意 | 原典の記載+出典外 |

## ⑥ 道具

**一行で**: 公開の道具では [[Langfuse]]、エージェントの部品集を作る会社の製品では LangSmith がある。

> [!example]- 場面(創作)
> 記録と採点の道具を選びたいが、候補が多すぎて、何で比べればいいのか分からない。

**説明** — Langfuse の開発元は、比較相手として LangSmith・Braintrust・Arize・Galileo・Datadog を挙げる [O12]。取り込んだ資料はどれも開発元自身のもので、第三者の比較はまだない。

| # | 記述(出典) | 確度 |
|---|---|---|
| O12 | 比較相手と主張(MIT・OpenTelemetry native・self-hostable・agnostic・安価)([[Langfuse トップページ]] L23)。LangSmith は LangChain 社の記録・運用製品([[Building LangGraph (LangChain 2025)]]) | 開発元の主張 |

## ⑦ Wiki とのつながり

**一行で**: [[LLM・AIエンジニアリング]] の⑧で、6機能の1つに挙がった「中の記録」を厚くした話。

**説明** — ⑨の「作業後の自動点検」([[Harness engineering(AIの周りの指示とチェック)]])は、主にコードを書く AI の成果物を点検する。本ページは、AI を組み込んだアプリの出来そのものを点検する。点検の対象が違う(出典外の整理)。
