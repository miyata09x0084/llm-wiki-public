---
type: source
created: 2026-12-11
updated: 2026-12-11
tags: [技術, LLM, AIエージェント, Langfuse, オブザーバビリティ]
sources: ["raw/langfuse.com トップページ (2026-12-11取得).md"]
---

# Langfuse トップページ

> [!abstract] ひとことで
> AI を組み込んだアプリが「何を聞かれ、何を答え、いくらかかったか」を全部書き留め、点検・採点・改善するための道具を、開発元が紹介したページ。中身は MIT ライセンスで公開され、自前のサーバーでも動く。数字と他社比較はすべて開発元の自己申告である。

```mermaid
flowchart LR
  A["① アプリや<br>エージェント"] -->|"② 3つの取り込み口"| B["③ Langfuse に記録"]
  B --> C["④ 点検・採点・<br>比較実験"]
  C -->|"直す"| A
  B --> D["⑤ 大きな記録を<br>さばく裏側"]
```

## ⓪ このソースについて

**一行で**: Langfuse 公式サイトのトップページ(日付表記なし)を、サイトが用意する Markdown 版で 2026-12-11 に取得したもの。

**説明** — 売り込みのページなので、仕組みの説明は浅い。記録の取り方の深い話は [[What does a good trace look like (Langfuse)]]、採点の考え方は [[Evaluation Core Concepts (Langfuse)]] で補う。取得元: https://langfuse.com/(`/index.md`)

## ① Langfuse の機能の全体

**一行で**: AI への問い合わせを1件ずつ記録し、調べる・採点する・直すを1か所でできるようにする基盤。

> [!example]- 場面(創作)
> 社内で AI を使う機能が3つに増えた。費用はどれがいくらか、品質は上がっているか、指示文を変えたら何が起きたかを、別々の表計算で追っていて、もう限界だ。

**説明** — 開発元は自らを、会社の AI 呼び出しとエージェント(AI が自分で手順を進めて作業する仕組み)のすべてを1か所に集める「開いた基盤」と呼ぶ [L1]。機能は8つあり、処理の流れの記録(トレース)、AI への出入り口の中継(AI Gateway)、採点、指示文(プロンプト)の管理、試し打ちの画面、比較実験、人による確認、費用と待ち時間の監視である [L2]。どれも単独で使えるが、組み合わせると強いという [L3]。

| # | 原典の記述 | 確度 |
|---|---|---|
| L1 | "one open platform for every AI call your company makes and every agent your teams build. Track usage and costs, trace and evaluate agents, and use production logs to ship better AI. Cloud or self-hosted." | 開発元の記載 |
| L2 | Platform features: Observability(hierarchical traces、user / session / cost / latency / custom metadata で絞り込み)、AI Gateway(new)、Evaluation(LLM-as-a-judge・heuristic functions・human review。本番データと実験の両方)、Prompt management(コードから分離、one-click deployments and rollbacks)、Playground(本番の入力で試し、モデルを並べて比較)、Experiments、Human annotation(annotation queues で golden datasets 作成)、Cost and latency(dashboards と automated alerts) | 開発元の記載 |
| L3 | "Every component works standalone, and they excel when used together." | 開発元の記載 |

## ② 記録の取り込み口

**一行で**: 専用 SDK、業界標準の OpenTelemetry、Langfuse の中継点(AI Gateway)の3通り。

> [!example]- 場面(創作)
> 急いで記録を取りたいが、アプリのコードを触る時間がない。使っている AI は OpenAI と Anthropic だけで、別チームのサービスは Go で書かれている。

**説明** — いちばん手軽なのは中継点で、アプリが AI 会社に送る先と鍵を差し替えるだけで、コードを書き換えずに全部が記録される [L5]。ただし対象は OpenAI と Anthropic の呼び出しで、使うかどうかは任意である [L6]。専用の部品(SDK)は Python 版と TypeScript 版があり、ほかの言語は記録の業界標準の形式(OpenTelemetry)で送る [L4]。連携先は100以上ある [L7]。

| # | 原典の記述 | 確度 |
|---|---|---|
| L4 | Languages: Python・TypeScript の native SDK、Go・Java・.NET・Ruby・PHP・Swift は OpenTelemetry 経由。OpenTelemetry native(標準の trace 形式) | 開発元の記載 |
| L5 | AI Gateway: "swap the base URL and API key to route your OpenAI and Anthropic calls through Langfuse"。gateway keys で利用者・鍵ごとの費用、全呼び出しを自動 trace。自前の gateway も持ち込める | 開発元の記載 |
| L6 | AI Gateway は optional。SDK・OpenTelemetry と併用でき、gateway の呼び出しを既存の trace の中に出せる。セルフホストでも全機能使える | 開発元の記載 |
| L7 | 100+ integrations。Gateways: LiteLLM・OpenRouter・Vercel AI Gateway・Portkey・Kong・Helicone。Agent frameworks: LangChain・Vercel AI SDK・LiteLLM・Pydantic AI・Google ADK・CrewAI・LiveKit。Model providers: OpenAI・Anthropic・Amazon Bedrock・Azure OpenAI・Mistral AI・Google Gemini・xAI・vLLM・Groq。Coding agents and tools: Claude Code・Cursor・Codex・OpenWebUI・Dify・n8n・PostHog | 開発元の記載 |

## ③ アプリの遅さへの影響

**一行で**: SDK の記録は裏でまとめて送るので待たせない。中継点だけは通り道に入る。

> [!example]- 場面(創作)
> 記録を入れたら応答が遅くなった、と言われるのが怖い。Langfuse が落ちたらアプリまで止まるのでは、とも心配になった。

**説明** — 記録は非同期(その場で終わらせず後で処理する方式)で、背景処理と自動のまとめ送りをするので、アプリを止めない [L8]。中継点はアプリと AI 会社の間に入るため、Rust で低遅延向けに作ったと説明するが、数値はない [L9]。プロンプトは SDK の手元に写しを持つので2回目以降は待ちが増えず、Langfuse に届かなくてもアプリは動く [L10]。

| # | 原典の記述 | 確度 |
|---|---|---|
| L8 | "Tracing with the SDKs and OpenTelemetry is async and doesn't block your application." automatic batching and queuing | 開発元の記載 |
| L9 | AI Gateway "sits in the request path ... built in Rust and optimized for low latency" | 開発元の記載。遅延の数値なし(未確認) |
| L10 | Prompts are cached client-side in the SDKs(初回以降 latency impact なし)。guaranteed availability で Langfuse に届かなくても動作 | 開発元の記載 |

## ④ 普通の監視ツールとの違い

**一行で**: 1件ごとの記録が桁違いに大きい AI の性質に合わせ、置き場を役割で分けた。

> [!example]- 場面(創作)
> 問い合わせボットが変な回答をした。いつもの監視ツールには処理時間が並ぶだけで、AI に何を渡し何が返ったかの全文がない。全文を残そうとすると、ツールが重くて止まりそうになる。

**説明** — 従来の監視は、処理1区間の小さな記録(span)を大量にさばく前提で作られている。AI では各段が長い入出力を丸ごと抱えるので、その前提では規模が大きくなると扱えない、と開発元は言う [L11]。そこで、集計・分析向けのデータベース(OLAP の ClickHouse)に記録をため、受け取りは待ち行列(Redis のキュー)で後回しにし、長い本文は別の置き場(S3)に逃がし、プロンプトは利用者に近い拠点にキャッシュする構成にした [L12]。

| # | 原典の記述 | 確度 |
|---|---|---|
| L11 | "Traditional observability handles many small spans. LLM systems run differently: every step carries rich, verbose I/O that legacy platforms cannot handle at scale." | 開発元の主張 |
| L12 | Architecture: ClickHouse OLAP database、async ingestion via Redis queue、S3/blob storage for large payloads、edge-cached prompts。"a ClickHouse backend queries millions of traces in milliseconds" | 開発元の記載。速度は自己申告 |

〔出典外〕OLAP は、記録の追加より集計・分析の問い合わせに強い、列指向のデータベース方式。

## ⑤ ライセンス・セルフホスト・料金

**一行で**: 全機能が MIT ライセンスで、自前運用は無料・上限なし。クラウド版は月5万単位まで無料。

> [!example]- 場面(創作)
> 医療系の顧客データは社外のクラウドに出せない。自社のサーバーで動かしたいが、有料版でしか使えない機能があるのかが気になる。

**説明** — 自由に使い・改変してよい許諾(MIT ライセンス)で全機能が公開され、自前のサーバーでの運用(セルフホスト)は無料で使用量の上限もない [L13]。導入はコンテナや Kubernetes、主要3クラウド向けの構築テンプレートで行う [L14]。有料の企業向けプランは管理機能を足すもので、クラウド版は記録・採点などの件数を「単位」として数える従量課金である [L15][L16]。

| # | 原典の記述 | 確度 |
|---|---|---|
| L13 | "all product features are MIT licensed"。Self-hosting is free under MIT、全コア機能(observability・evaluation・prompt management・datasets)を unlimited usage で。インフラ費だけ自己負担 | 開発元の記載 |
| L14 | Docker Compose、Kubernetes(Helm)、Terraform for AWS・GCP・Azure | 開発元の記載 |
| L15 | Self-hosted Enterprise plan: project-level RBAC、audit logs、data retention policies、management APIs、SLA 付き dedicated support | 開発元の記載 |
| L16 | Cloud: free Hobby plan(no credit card)。free tier 50k units/月。有料は graduated pricing。trace・observation・score・facet result がそれぞれ1 billable unit。volume discounts は自動 | 開発元の記載 |
| L17 | APIs and exports: REST APIs、query SDK、S3 blob storage export。"will not lock in your data" | 開発元の記載 |

## ⑥ エージェントからの操作

**一行で**: アプリ内の AI 助手 Halo と、外のコーディング AI 向けのスキル・CLI・MCP の両方から扱える。

> [!example]- 場面(創作)
> Claude Code に「このアプリに記録を仕込んで」と頼みたい。Langfuse の使い方を毎回一から説明せずに済む方法はないか。

**説明** — Langfuse の中では AI 助手が本番の記録を調べ、人が承認した操作を実行する [L18]。外のコーディング用 AI には、作業手順書(スキル)、端末からの操作手段(CLI)、AI と外部の道具をつなぐ共通規格(MCP)の接続口を用意している [L19]。サイトの全ページは URL 末尾に `.md` を付けると Markdown で返る [L20]。

| # | 原典の記述 | 確度 |
|---|---|---|
| L18 | Halo, the Langfuse Assistant(in-app): investigate production data、turn findings into approved actions。Debug traces、optimize spend、build evals | 開発元の記載 |
| L19 | SKILL.md(github.com/langfuse/skills。prompts・traces・evals を自然言語で管理)、Langfuse CLI(full API access。agent workflows・scripts・CI/CD)、Langfuse MCP server(evals 実行、prompts 管理、traces・scores・metrics 照会)、docs MCP server | 開発元の記載 |
| L20 | 各ページは `.md` 付与または `Accept: text/markdown` で Markdown。llms.txt が機械向け索引 | 確認済み(取得時に実際に .md 版を取得) |

## ⑦ 利用規模とセキュリティ

**一行で**: 大企業での利用と大量の処理を掲げるが、すべて開発元の自己申告。

> [!example]- 場面(創作)
> 情報システム部から「その道具、データはどの国に置くの? 第三者の認証は?」と聞かれた。

**説明** — 規模の数字は検証方法が書かれていない [L21]。外部監査によるセキュリティ認証(SOC 2 Type II・ISO 27001)と、データの置き場所として日本を選べる点は、日本での利用を考えるときに効く [L22]。

| # | 原典の記述 | 確度 |
|---|---|---|
| L21 | Fortune 50 のうち21社、100,000+ engineers、110B+ observations/月、65M+ SDK installs/月、50,000+ companies、99.9% uptime、35,000+ GitHub stars、5,000+ Discord members | 自己申告・未検証 |
| L22 | SOC 2 Type II、ISO 27001、GDPR、HIPAA-ready region、data regions: EU・US・Japan、Gov 向けに FIPS 140-3 validated modules と hardened images。保存時・通信時の encryption、セルフホストでは data masking と自前の暗号鍵 | 開発元の記載 |

## ⑧ 他ツールとの比較

**一行で**: 比較相手は LangSmith・Braintrust・Arize・Galileo・Datadog で、違いは許諾・標準形式・自前運用・非依存の4点と主張。

> [!example]- 場面(創作)
> 上司に「LangSmith じゃだめなの?」と聞かれた。違いを一言で答えたい。

**説明** — 開発元は、同じ作業量ならクラウド版が LangSmith などより安いとも書く [L23]。比較の中身は別ページにあり、このページだけでは確かめられない。

| # | 原典の記述 | 確度 |
|---|---|---|
| L23 | vs LangSmith・Braintrust・Arize・Galileo・Datadog Agent Observability: MIT licensed、OpenTelemetry native、Cloud と同規模で self-hostable、model- and framework-agnostic。"On a representative workload, Langfuse Cloud is cheaper than LangSmith, Braintrust, Arize, and Datadog Agent Observability." | 開発元の主張・未確認 |

## ⑨ Wiki とのつながり

**一行で**: [[LLM・AIエンジニアリング]] の⑧で、6機能の1つ「中の記録」を担う道具にあたる。

**説明** — [[Building LangGraph (LangChain 2025)]] では、この役を同社製品 LangSmith が担っていた。Langfuse は公開・自前運用できる代わりの選択肢で、連携先に LangChain も挙がる。考え方の全体は [[LLMオブザーバビリティ(トレースと評価)]]、製品としては [[Langfuse]]。
