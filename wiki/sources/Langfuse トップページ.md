---
type: source
created: 2026-12-11
updated: 2026-12-11
tags: [技術, LLM, AIエージェント, Langfuse, オブザーバビリティ]
sources: ["raw/langfuse.com トップページ (2026-12-11取得).md"]
---

# Langfuse トップページ

> **要するに何?** — AI を組み込んだアプリが「何を聞かれ、何を答え、いくらかかったか」を全部書き留め、点検・採点・改善するための道具を、開発元が紹介したページである。中身は誰でも使える形で公開され、自分のサーバーでも動く。利用規模の数字と他社比較は、すべて開発元の自己申告である。

```mermaid
flowchart LR
  A["① AI を使うアプリ"] -->|"② 3つの取り込み口"| B["③ Langfuse に記録"]
  B --> C["④ 点検・採点・<br>比較実験"]
  C -->|"直す"| A
  B --> D["⑤ 大量の記録を<br>さばく裏側"]
```

## このページは何?

Langfuse 公式サイトのトップページ(日付表記なし)を、2026-12-11 にサイトが用意する Markdown 版で取得したものである。売り込みのページなので、仕組みの説明は浅い。記録の取り方は [[What does a good trace look like (Langfuse)]]、採点の考え方は [[Evaluation Core Concepts (Langfuse)]] で補う。取得元: https://langfuse.com/(`/index.md`)

## Langfuse は何をする道具なの?(図③④)

会社の AI への問い合わせと、AI が自分で手順を進めて作業する仕組み(エージェント)のすべてを1か所に集め、調べる・採点する・直すをそこで行う基盤である。開発元は自らを「開いた基盤」と呼び、クラウド版と自前運用の両方を用意する(開発元の記載)。

機能は8つある。処理の流れを入れ子で残す記録(トレース。利用者・会話・費用・待ち時間・独自の付加情報で絞り込める)、AI 会社への通り道の中継(新機能)、採点(AI による採点・決まった計算・人の確認。本番データと実験の両方)、指示文(プロンプト)をコードから切り離した管理(1クリックで反映・巻き戻し)、本番の入力で試し AI を並べて比べる試し打ちの画面、比較実験、人の確認待ちの列で正解データを作る仕組み、費用と待ち時間の集計画面と自動の警告である。どれも単独で動くが、組み合わせると強いという(開発元の記載)。

## 記録はどこから取り込むの?(図②)

取り込み口は、専用の部品(SDK)、記録の業界標準の形式(OpenTelemetry)、Langfuse の中継点(AI Gateway)の3通りである。SDK は Python 版と TypeScript 版があり、Go・Java・.NET・Ruby・PHP・Swift は OpenTelemetry で送る。Langfuse は OpenTelemetry の形式をそのまま扱える(開発元の記載)。

いちばん手軽なのは AI Gateway で、アプリが AI 会社に送る先の住所と鍵を差し替えるだけで、OpenAI と Anthropic への呼び出しがすべて記録される。専用の鍵で利用者・鍵ごとの費用も分かり、自前の中継点も持ち込める。使うかどうかは任意で、SDK・OpenTelemetry と併用でき、中継点の呼び出しを既存の記録の中に表示できる。自前運用でも全機能が使える(開発元の記載)。

## どんな道具とつながるの?

連携先は100以上ある(開発元の記載)。原典が挙げる例は次のとおり。
- 中継点 — LiteLLM・OpenRouter・Vercel AI Gateway・Portkey・Kong・Helicone
- エージェントの枠組み — LangChain・Vercel AI SDK・LiteLLM・Pydantic AI・Google ADK・CrewAI・LiveKit
- AI の提供元 — OpenAI・Anthropic・Amazon Bedrock・Azure OpenAI・Mistral AI・Google Gemini・xAI・vLLM・Groq
- コーディング用 AI などの道具 — Claude Code・Cursor・Codex・OpenWebUI・Dify・n8n・PostHog

## 記録を取るとアプリは遅くならないの?

SDK と OpenTelemetry での記録は遅くならない、と開発元は言う。その場で終わらせず後で処理する方式(非同期)で、裏で自動的にまとめて送り、順番待ちさせるからである。

例外は AI Gateway で、アプリと AI 会社の間の通り道に入る。開発元は Rust で作り待ち時間を短くしたと説明するが、数値は示していない(未確認)。指示文は SDK が手元に写し(キャッシュ)を持つので、初回の取得後は待ちが増えず、Langfuse に届かないときもアプリは動き続ける(開発元の記載)。

## なぜ普通の監視ツールでは足りないの?

AI では1件ごとの記録が桁違いに大きいから、と開発元は主張する。従来の監視は、処理の1区間ごとの小さな記録(span)を大量にさばく前提で作られている。AI の各段は長い入出力を丸ごと抱えるので、従来の作りでは規模が大きくなると扱えないという(開発元の主張)。

## 裏側はどう作られているの?(図⑤)

置き場を役割で分けている。記録は集計・分析向けのデータベース(OLAP。ClickHouse という製品)にため、受け取りは待ち行列(Redis のキュー)で後回しにし、長い本文は大きなファイルの置き場(S3 などのストレージ)に逃がし、指示文は利用者に近い拠点にキャッシュする(開発元の記載)。開発元は「数百万件の記録を数ミリ秒で問い合わせる」と書くが、速度は自己申告である。OLAP は、記録の追加より集計・分析の問い合わせに強い、列ごとにデータを持つ方式である(出典外)。

## お金はかかるの?

自分のサーバーで動かす(セルフホスト)なら無料で、使用量の上限もない。全機能が、自由に使い・改変してよい許諾(MIT ライセンス)で公開されており、記録・採点・指示文の管理・試験データの全機能を上限なしで使える。自己負担はサーバー代だけである(開発元の記載)。

クラウド版には、クレジットカード不要の無料プランがあり、月5万「単位」まで無料である。記録1件・段1つ・点数1つ・集計結果1つがそれぞれ1単位(billable unit)と数えられ、有料分は使うほど単価が下がる段階制で、量による割引は自動でかかる(開発元の記載)。

## 自分のサーバーではどう動かすの?

動かし方は3通り用意されている。複数の部品をまとめて起動する道具(Docker Compose)、大きな運用向けの管理基盤(Kubernetes。Helm で導入)、AWS・GCP・Azure の構築を自動で行うテンプレート(Terraform)である(開発元の記載)。

有料の企業向けプランは管理機能を足すもので、プロジェクト単位の権限管理、操作の記録、データの保存期間の規則、管理用の窓口、保証付きの専用サポートが付く(開発元の記載)。

## データは外へ持ち出せるの?

持ち出せる。外から呼べる窓口(REST API)、問い合わせ用の SDK、S3 への書き出しがあり、開発元は「データを囲い込まない」と書く(開発元の記載)。

## AI エージェントから操作できるの?

できる。Langfuse の中では AI 助手 Halo が本番の記録を調べ、見つけたことを人が承認した操作に変える。記録の原因探し、費用の削減、採点の仕組みづくりに使う(開発元の記載)。

外のコーディング用 AI には3つの入口がある。作業手順書(スキル。`SKILL.md` で、指示文・記録・採点を言葉で管理)、端末からの操作手段(CLI。全機能を呼べ、自動化の流れにも組み込める)、AI と外部の道具をつなぐ共通規格(MCP)の接続口(採点の実行・指示文の管理・記録や点数の照会。説明書用の接続口も別にある)である(開発元の記載)。

## サイト自体は AI に読ませやすいの?

読ませやすい。各ページは URL の末尾に `.md` を付けるか、Markdown を求める指定(`Accept: text/markdown`)で Markdown 版が返る。機械向けの目次(llms.txt)もある。`.md` 版はこのページの取得で実際に確かめた(確認済み)。

## どれくらい使われているの?

開発元は大きな数字を並べるが、すべて自己申告で、測り方は書かれていない(未検証)。米国の売上上位50社のうち21社、10万人以上の技術者、月1,100億件以上の記録、SDK の月6,500万回以上の導入、5万社以上、稼働率99.9%、GitHub のスター3万5,000以上、Discord の参加者5,000人以上である。

## 安全面はどうなっているの?

外部監査によるセキュリティの認証(SOC 2 Type II・ISO 27001)を持つ、と開発元は書く。ほかに、EU の個人データ規則への準拠、米国の医療データ規則に備えた置き場、政府向けの検証済み暗号部品と堅くした実行環境がある。データは保存中も通信中も暗号化され、置き場所は EU・米国・日本から選べる。自前運用では、データの一部を伏せる機能と自前の暗号鍵も使える(開発元の記載)。日本を置き場所に選べる点は、日本での利用を考えるときに効く。

## 他の道具と比べてどうなの?

比較相手は LangSmith・Braintrust・Arize・Galileo・Datadog(AI エージェントの監視)で、開発元は違いを4点挙げる。MIT ライセンスであること、OpenTelemetry をそのまま扱えること、クラウド版と同じ規模で自前運用できること、特定の AI や枠組みに縛られないことである。さらに「典型的な作業量では、クラウド版は LangSmith・Braintrust・Arize・Datadog より安い」とも書く。比較の中身は別ページにあり、このページだけでは確かめられない(開発元の主張・未確認)。

## この Wiki のどの話とつながるの?

[[LLM・AIエンジニアリング]] の、AI アプリを支える6つの機能のうち「中の記録」を担う道具にあたる。[[Building LangGraph (LangChain 2025)]] ではこの役を同社製品 LangSmith が担っていた。Langfuse は公開され自前でも運用できる代わりの選択肢で、連携先に LangChain も挙がる。

## 関連

[[Langfuse]] / [[LLMオブザーバビリティ(トレースと評価)]] / [[What does a good trace look like (Langfuse)]] / [[Evaluation Core Concepts (Langfuse)]] / [[LLM・AIエンジニアリング]] / [[Building LangGraph (LangChain 2025)]]

原典の名前(索引): Observability, AI Gateway, Evaluation(LLM-as-a-judge・heuristic functions・human review), Prompt management, Playground, Experiments, Human annotation(annotation queues・golden datasets), Cost and latency, hierarchical traces, gateway keys, ClickHouse, Redis queue, S3/blob storage, edge-cached prompts, Hobby plan, graduated pricing, billable unit, Docker Compose, Kubernetes(Helm), Terraform, project-level RBAC, audit logs, data retention policies, management APIs, query SDK, Halo, `SKILL.md`(github.com/langfuse/skills), Langfuse CLI, Langfuse MCP server, docs MCP server, llms.txt, SOC 2 Type II, ISO 27001, GDPR, HIPAA-ready region, FIPS 140-3 validated modules, hardened images, data masking
