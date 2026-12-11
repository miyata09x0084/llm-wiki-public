---
type: entity
created: 2026-12-11
updated: 2026-12-11
tags: [技術, LLM, AIエージェント, ツール, Langfuse, オブザーバビリティ]
sources: ["raw/langfuse.com トップページ (2026-12-11取得).md", "raw/langfuse.com What does a good trace look like (2026-12-11取得).md", "raw/langfuse.com Evaluation Core Concepts (2026-12-11取得).md"]
---

# Langfuse

> [!abstract] ひとことで
> AI を組み込んだアプリの動きを記録し、採点し、直すための基盤。全機能が MIT ライセンスで公開され、開発元のクラウドでも自前のサーバーでも動く。

```mermaid
flowchart LR
  I["① 取り込み口<br>SDK・OpenTelemetry・AI Gateway"] --> T["② 記録する<br>trace"]
  P["③ 指示文を管理<br>prompt"] --> T
  T --> E["④ 採点する<br>score"]
  D["⑤ 試験問題で比べる<br>dataset・experiment"] --> E
  E -->|"直す"| P
```

## ① 何者か

**一行で**: AI アプリの記録・採点・改善をまとめて扱う、公開された基盤(LLM エンジニアリング基盤)。

> [!example]- 場面(創作)
> 同僚に「Langfuse って何? よくある監視ツール?」と聞かれた。

**説明** — 開発元は「最も広く使われている公開の LLM エンジニアリング基盤」と自称する [N1]。自由に使い改変してよい許諾(MIT ライセンス)で、全機能が公開されている [N2]。紹介ページの要約は [[Langfuse トップページ]]。

| # | 記述(出典) | 確度 |
|---|---|---|
| N1 | "the most widely adopted open-source LLM engineering platform"([[Langfuse トップページ]]) | 自己申告 |
| N2 | all product features are MIT licensed。サイト https://langfuse.com/ 、リポジトリ https://github.com/langfuse/langfuse | 開発元の記載 |

## ② できること

**一行で**: 記録(トレース)・採点・指示文(プロンプト)の管理・試験問題での比較実験の4つが中心。

> [!example]- 場面(創作)
> 機能が多くて、最初から全部入れるのは重そうだ。まず何から使えばいいのか。

**説明** — どれも単独で使えるが、組み合わせると強い [N3]。多くのチームは記録だけで始め、必要に応じて他の機能を足す [N4]。記録の取り方は [[What does a good trace look like (Langfuse)]]、採点と実験は [[Evaluation Core Concepts (Langfuse)]]、考え方の全体は [[LLMオブザーバビリティ(トレースと評価)]]。

| # | 記述(出典) | 確度 |
|---|---|---|
| N3 | Observability・AI Gateway・Evaluation・Prompt management・Playground・Experiments・Human annotation・Cost and latency の8機能。"Every component works standalone"([[Langfuse トップページ]] L2・L3) | 開発元の記載 |
| N4 | "Many teams start with tracing alone and adopt other features as they need them."([[Langfuse トップページ]] Q&A) | 開発元の記載 |

## ③ 記録の取り込み方

**一行で**: 専用 SDK・業界標準の OpenTelemetry・中継点(AI Gateway)の3通り。

> [!example]- 場面(創作)
> 使っている部品集は LangChain だ。記録のコードを自分で書かずに済むのか知りたい。

**説明** — 中継点は、接続先と鍵を差し替えるだけで AI への問い合わせを全部記録する新機能で、使わなくてもよい [N5]。連携先は100以上で、LangChain や Claude Code も含まれる [N6]。

| # | 記述(出典) | 確度 |
|---|---|---|
| N5 | Python・TypeScript の native SDK、他言語は OpenTelemetry。AI Gateway は OpenAI・Anthropic の呼び出しを base URL と API key の差し替えで経由させる。optional([[Langfuse トップページ]] L4〜L6) | 開発元の記載 |
| N6 | 100+ integrations(LangChain・Vercel AI SDK・Claude Code・Cursor・Dify・n8n ほか)([[Langfuse トップページ]] L7) | 開発元の記載 |

## ④ 始め方と料金

**一行で**: クラウド版の無料プラン(月5万単位)か、無料・上限なしのセルフホストで始める。

> [!example]- 場面(創作)
> 個人の試作でまず試したい。クレジットカードを登録せずに始められるか。

**説明** — クラウド版は記録・採点などの件数を単位として数える従量課金で、無料枠にクレジットカードは要らない [N7]。自前運用は無料で、企業向けの有料プランは権限管理や操作の記録などを足す [N8]。

| # | 記述(出典) | 確度 |
|---|---|---|
| N7 | free Hobby plan、50k units/月、no credit card。有料は graduated pricing、trace・observation・score・facet result が各1 billable unit([[Langfuse トップページ]] L16) | 開発元の記載 |
| N8 | self-hosting は MIT で free・unlimited usage。Enterprise は project-level RBAC・audit logs・data retention policies・management APIs・SLA 付き support([[Langfuse トップページ]] L13・L15) | 開発元の記載 |

## ⑤ LangSmith との違い

**一行で**: 役割は同じ「記録と採点」で、Langfuse は許諾の自由さ・標準形式・自前でも同規模で動くことを違いに挙げる。

> [!example]- 場面(創作)
> チームは LangGraph を使っている。「記録も同じ会社の LangSmith にするのが自然では」と言われた。

**説明** — LangSmith は、[[LangGraph]] を作る LangChain 社の製品である。開発元は「同じ作業量なら LangSmith より安い」とも書くが、これは Langfuse 側の主張で、LangSmith 側の資料や第三者の比較は取り込んでいない [N9]。

| # | 記述(出典) | 確度 |
|---|---|---|
| N9 | MIT licensed・OpenTelemetry native・Cloud と同規模で self-hostable・model- and framework-agnostic。Langfuse Cloud は representative workload で LangSmith より安い([[Langfuse トップページ]] L23) | 開発元の主張・未確認 |

## ⑥ 使うときの注意

**一行で**: 記録の段の名前は決めたら変えない。利用規模の数字は自己申告として読む。

> [!example]- 場面(創作)
> 導入して1か月。AI のモデルを替えたら、集計画面のグラフが一斉に空になった。

**説明** — 採点や集計は名前で対象を探すので、名前を変えるとエラーも出さずに黙って外れる [N10]。名前に実行ごとの値や AI の名前を入れないのも同じ理由である。

| # | 記述(出典) | 確度 |
|---|---|---|
| N10 | 名前は "treat them like an API"。変えると evaluators・dashboard queries・saved filters が silently stop matching([[What does a good trace look like (Langfuse)]] T13〜T16) | 原典の記載 |
| N11 | 50,000+ companies、110B+ observations/月 など([[Langfuse トップページ]] L21) | 自己申告・未検証 |
