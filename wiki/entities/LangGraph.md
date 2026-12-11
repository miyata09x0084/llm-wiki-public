---
type: entity
created: 2026-12-04
updated: 2026-12-11
tags: [技術, LLM, AIエージェント, ツール, LangGraph]
sources: ["raw/blog.langchain.com Building LangGraph (2026-12-04取得).md", "raw/langfuse.com トップページ (2026-12-11取得).md"]
---

# LangGraph

> **要するに何?** — AI が自分で手順を進めて作業する仕組みを、本番で止まらず動かすための、無料公開の部品集である。
> LangChain 社が作っている。手軽さより、細かく制御できることと、途中で落ちても続きから再開できることを優先している。

```mermaid
flowchart TB
  A["① 手軽に作る層<br>LangChain / Deep Agents"] --> B["② LangGraph<br>(実行の土台)"]
  B --> C["③ 運用・記録の製品<br>LangSmith"]
```

## LangGraph は何なの?

AI が自分で手順を進めて作業する仕組み(エージェント)を作り、動かすための部品集(フレームワーク)である。
誰でも中身を見て使える形で公開されている(OSS)。Python 版と JavaScript 版がある。設計の考え方は [[Building LangGraph (LangChain 2025)]]、実行の仕組みは [[Pregel実行モデル(BSP)]]。
- リポジトリ: https://github.com/langchain-ai/langgraph
- 公式ドキュメント: https://docs.langchain.com/oss/python/langgraph/overview

## どんな書き方で作るの?

流れ図として組む書き方(StateGraph)と、普通の関数として書く書き方(Functional API)の2つがある。
どちらで書いても、裏では同じ実行エンジン(PregelLoop)が動く。最初期にあった「共有データを持たない流れ図」の書き方は廃止された。出典: [[Building LangGraph (LangChain 2025)]]

## LangChain や LangSmith とは、どういう関係なの?

LangChain と Deep Agents が手軽に作るための上の層で、LangGraph はその下で動く実行の土台である(図①②)。
- LangGraph は、前身の LangChain の作り直しとして始まった。出典: [[Building LangGraph (LangChain 2025)]]
- 1.0(2025-10-22)で関係が逆転し、LangChain は LangGraph の実行の土台の上で作り直された。同時に `langgraph.prebuilt` は非推奨になり、機能は `langchain.agents` へ移った。出典: [公式 v1 リリースノート](https://docs.langchain.com/oss/python/releases/langgraph-v1)(検索結果の要約で確認、本文は未精読)
- LangSmith は、動きの記録と本番運用を担う同社の製品である(図③)
- 記録と採点の役は、他社の公開製品 [[Langfuse]] でも担える。Langfuse は LangChain との連携を用意している。出典: [[Langfuse トップページ]]

## どんなときに使うべきなの?

途中保存・人の確認・途中経過の表示などが要る、長く動くエージェントを作るときである。
開発元自身が、道具を使わず1回 AI に聞くだけの短い処理なら、LangGraph もほかの部品集も要らないかもしれない、と書いている。出典: [[Building LangGraph (LangChain 2025)]]

## どこから学べばいいの?

公式の学習資料は [[LangGraphを学ぶ公式リソースリスト]] にまとめてある。
