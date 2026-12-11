---
type: answer
created: 2026-12-04
updated: 2026-12-04
tags: [技術, LLM, AIエージェント, LangGraph, 学習]
sources: ["raw/blog.langchain.com Building LangGraph (2026-12-04取得).md"]
---

# LangGraphを学ぶ公式リソースリスト

> **要するに何?** — AI エージェントの部品集 [[LangGraph]] を全体から理解するための、開発元が出している資料の読書リストである。
> 「なぜこう作ったか」→「中心の考え方」→「手を動かす」→「中身を読む」の順に読むと、つまずきにくい。

> 出典: 2026-12-04 のチャットでの調査(Web 検索と、#1 の本文取得)。Wiki に取り込むたびに「状況」欄を更新する(☐ 未読 / ✅ 取り込み済み)。リンク先の中身は、✅ 以外は検索結果の要約でしか確認していない。

## まず、何から読めばいいの?

#1 の設計ブログを最初に読む。
機能の一覧より先に「何を前提に、何を捨てて作ったか」を知っておくと、後で読む公式ドキュメントの各ページが、どの困りごとに対応するものかが分かるためである。

| # | 状況 | 段 | 資料 | 発行・日付 | ページ |
|---|---|---|---|---|---|
| 1 | ✅ | A 設計思想 | [Building LangGraph: Designing an Agent Runtime from first principles](https://blog.langchain.com/building-langgraph) | LangChain ブログ 2025-09-04 | [[Building LangGraph (LangChain 2025)]] |
| 2 | ☐ | A 設計思想 | [LangChain & LangGraph 1.0 発表](https://blog.langchain.com/langchain-langgraph-1dot0) / [v1 リリースノート](https://docs.langchain.com/oss/python/releases/langgraph-v1) | 2025-10-22 | — |
| 3 | ☐ | A 設計思想 | [3 Years of Graph Engineering with LangGraph](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph) | LangChain ブログ 2026-07-22 | — |
| 4 | ☐ | A 設計思想 | [Frameworks, runtimes, and harnesses](https://docs.langchain.com/oss/python/concepts/products)(LangChain・LangGraph・Deep Agents の役割分担) | 公式ドキュメント | — |

## 中心になる考え方は、どこで学ぶの?

公式ドキュメント(docs.langchain.com)の概念ページで学ぶ。
Python 版の URL の `python` を `javascript` に変えると、JavaScript 版が読める。

| # | 状況 | 資料 | 中身 |
|---|---|---|---|
| 5 | ☐ | [Overview](https://docs.langchain.com/oss/python/langgraph/overview) | 全体の位置づけ。LangChain なしでも使える |
| 6 | ☐ | [Thinking in the Graph API](https://docs.langchain.com/oss/python/langgraph/thinking-in-graph-api.md) | 処理を段と共有データに分けて考える方法 |
| 7 | ☐ | [Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) | 流れ図として組む書き方の詳細 |
| 8 | ☐ | [Functional API](https://docs.langchain.com/oss/python/langgraph/functional-api.md) / [使い方](https://docs.langchain.com/oss/python/langgraph/use-functional-api) | 普通の関数として書く書き方 |
| 9 | ☐ | [Durable execution](https://docs.langchain.com/oss/python/langgraph/durable-execution) | 落ちても続きから再開する仕組み。保存の頻度を選べる |
| 10 | ☐ | [Memory](https://docs.langchain.com/oss/python/concepts/memory) | 1つの会話の中の記憶と、会話をまたぐ記憶 |
| 11 | ☐ | [Fault Tolerance in LangGraph](https://www.langchain.com/blog/fault-tolerance-in-langgraph) | やり直し・時間切れ・エラー処理(ブログ 2026-06-04) |

## 手を動かして学ぶには、何を使うの?

開発元の無料講座 LangChain Academy と、その教材リポジトリを使う。

| # | 状況 | 資料 | 中身 |
|---|---|---|---|
| 12 | ☐ | [Introduction to LangGraph](https://academy.langchain.com/courses/intro-to-langgraph) | 公式の無料講座。単純な流れ図 → 分岐 → エージェント → 記憶 → 開発画面 → 公開まで |
| 13 | ☐ | [langchain-academy](https://github.com/langchain-ai/langchain-academy) | #12 の教材ノートブック(Python 3.11〜3.13) |
| 14 | ☐ | [langgraph-101](https://github.com/langchain-ai/langgraph-101) | 公式のハンズオン教材 |
| 15 | ☐ | [Ambient Agents](https://academy.langchain.com/courses/ambient-agents) | 応用。裏で動き続けるエージェント |
| 16 | ☐ | [Building Prod with Jev and LangGraph](https://www.langchain.com/blog/building-prod-with-jev-and-langgraph) | 本番の事例(ブログ 2026-09-25) |

## 中身の実装まで追うには、何を読むの?

本体のリポジトリ [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) を読む。
実行エンジンは、段を一斉に動かして決まった順で合流させる方式で作られている([[Pregel実行モデル(BSP)]])。この方式を先に知っておくと、コードの読む順番が決まる。

## 読まなくていいものは?

v1.0(2025-10)より前に書かれた第三者の解説は、後回しでよい。
1.0 で LangChain と LangGraph の上下関係が入れ替わり、`langgraph.prebuilt` も非推奨になった。古い解説は、今と違う関係や書き方を前提にしていることが多い。同じ理由で、#1 の記事末尾にある旧ドキュメントの URL(langchain-ai.github.io/langgraph)も使わない。
