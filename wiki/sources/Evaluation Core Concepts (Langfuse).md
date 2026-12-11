---
type: source
created: 2026-12-11
updated: 2026-12-11
tags: [技術, LLM, 評価, Langfuse, オブザーバビリティ]
sources: ["raw/langfuse.com Evaluation Core Concepts (2026-12-11取得).md"]
---

# Evaluation Core Concepts (Langfuse)

> [!abstract] ひとことで
> AI アプリの出来を測るための基本の考え方と用語をまとめたページ。出荷前に試験問題で測ることと、本番の実データを測ることを往復させ、本番で見つけた失敗を試験問題に足していく。採点結果は、誰がどう付けても「スコア」という1つの形で残す。

```mermaid
flowchart LR
  A["① 出荷前の試験<br>offline evaluation"] -->|"良ければ出す"| B["② 本番の見張り<br>online evaluation"]
  B -->|"③ 見落としを<br>dataset に足す"| A
  A -.-> C["④ 結果は<br>すべて score"]
  B -.-> C
```

## ⓪ このソースについて

**一行で**: Langfuse 公式ドキュメントの「評価」の章の基本概念ページ(日付表記なし)。

**説明** — 用語は Langfuse の機能名に沿うが、輪の考え方は特定の道具に限らない。何を測るべきかの決め方は、同社の学習サイト(Langfuse Academy)に回している [E1]。取得元: https://langfuse.com/docs/evaluation/core-concepts

| # | 原典の記述 | 確度 |
|---|---|---|
| E1 | 何を測るか迷うなら Academy の "Choosing what to evaluate"(観測された失敗を少数の指標に落とす)と "Writing good evaluators"(評価を信頼できるものにする)を参照 | 原典の記載 |

## ① 評価の輪

**一行で**: 出荷前の試験(オフライン評価)と本番の見張り(オンライン評価)を往復させる。

> [!example]- 場面(創作)
> 指示文を直すたびに、手で10問ほど試して「良さそう」で出している。本番で何が起きているかは、苦情が来るまで分からない。

**説明** — 出荷前は、決まった試験問題の束に新しい指示文や AI を当て、点数を見て直し、良ければ出す [E2]。本番では実際の利用の記録を採点して問題を探し、試験問題が想定していなかった例(エッジケース)を見つけたら試験問題に足す [E3]。開発元はこれを5段の輪として説明する [E4]。

| # | 原典の記述 | 確度 |
|---|---|---|
| E2 | Offline evaluation: deploy 前に fixed dataset で試す。新しい prompt や model を test cases に当て、scores を見て iterate、良ければ deploy。Langfuse では Experiments で行う | 原典の記載 |
| E3 | Online evaluation: live traces を score して実トラフィックの問題を捕まえる。dataset が覆っていなかった edge cases は dataset に戻す | 原典の記載 |
| E4 | The AI Engineering Loop: Trace(traces・sessions・agents・prompts)→ Monitor(dashboards・LLM-as-judge・feedback)→ Build datasets(datasets・features-as-tests)→ Experiment(prompts・models・code variants)→ Evaluate(judges・custom evals・annotation)。本番は trace と monitor、開発は datasets → experiment → evaluate | 原典の記載 |

## ② 輪が回る実例

**一行で**: 問い合わせチャットの口調変更から、フランス語対応が試験問題に加わるまで。

> [!example]- 場面(原典の例を要約)
> 返答の口調を柔らかくしたら、試験で返答が長くなりリンクも抜けた。直して出した後、本番でフランス語の質問に英語で答えていたのが見つかった。

**説明** — 原典の9手順を縮めると、変更 → 出荷前の試験 → 直して再試験 → 出す → 本番で見張る → 想定外を発見 → 試験問題に追加 → 直して再試験、となる [E5]。こうして試験問題は、数問から現実の利用を映す多様な束へ育つ [E6]。

| # | 原典の記述 | 確度 |
|---|---|---|
| E5 | 例(customer support chatbot): ①prompt を less formal に ②deploy 前に dataset で experiment(offline)③tone は改善したが長くなり重要なリンクが抜けた ④prompt を直し再実験 ⑤deploy ⑥online evaluation で監視 ⑦フランス語の質問に英語で回答 ⑧そのクエリを dataset に追加 ⑨フランス語対応に直し再実験 | 原典の記載 |
| E6 | "Over time, your dataset grows from a couple of examples to a diverse, representative set of real-world test cases." | 原典の記載 |

## ③ 採点結果の形(スコア)

**一行で**: 人・AI・プログラム・利用者の反応のどれで付けても、結果は「スコア」1つの形で残す。

> [!example]- 場面(創作)
> 人の5段階評価、AI の採点、利用者の👍👎が、別々の場所に別々の形でたまっていて、並べて比べられない。

**説明** — スコアは名前・値・型を持ち、型は数値・分類・真偽・文章の4つである [E7]。付ける先は、1つの段、1回のやりとり、会話全体、実験の1回のどれでもよい [E8]。1つの形にそろえておけば、採点方法を替えても同じ画面で並べて比べられる(出典外の推論)。

| # | 原典の記述 | 確度 |
|---|---|---|
| E7 | Scores は評価結果を保存する universal data object。human annotation・LLM judge・programmatic check・end-user feedback のどれも score。name・value・data type(`NUMERIC`・`CATEGORICAL`・`BOOLEAN`・`TEXT`) | 原典の記載 |
| E8 | traces・observations・sessions・dataset runs に付けられる | 原典の記載 |

## ④ 採点の方法

**一行で**: 6つあり、主観的な評価を大量にこなすなら AI、答えが1つに決まるならプログラム、正解データ作りは人。

> [!example]- 場面(創作)
> 「返答の口調が丁寧か」と「出力の JSON の形が正しいか」を同じやり方で測ろうとして、行き詰まった。

**説明** — 方法ごとに向く場面が違う [E9]。新しい採点方法を入れたら、出てきた点数がまともかを分析画面(Score Analytics)で確かめるよう原典は勧める [E10]。

| # | 方法(原典の名前) | 何をするか / 向く場面 | 確度 |
|---|---|---|---|
| E9a | LLM-as-a-Judge | 決めた基準で LLM が評価 / 主観的評価を大量に(tone・accuracy・helpfulness) | 原典の記載 |
| E9b | Decision-model evaluator | 型の決まった問いに構造化した答え / 型の決まった判定を大量に(classification・rubric levels・yes/no flags) | 原典の記載 |
| E9c | Code evaluators | Python / TypeScript の処理で observations・traces・experiments を採点 / deterministic checks・structured output validation・業務規則 | 原典の記載 |
| E9d | Scores via UI | UI で手で付ける / quick quality spot checks | 原典の記載 |
| E9e | Annotation Queues | customizable queues で構造化した人の確認 / ground truth 作り・systematic labeling・チーム協働 | 原典の記載 |
| E9f | Scores via API/SDK | プログラムから付ける / custom evaluation pipelines・automated workflows | 原典の記載 |
| E10 | 新しい評価方法を入れるときは Score Analytics で analyze / sense-check | 原典の記載 |

## ⑤ 本番の採点の仕掛け方

**一行で**: 「何を採点するか」を決める規則(rule)に、「どう採点するか」を決める採点係(evaluator)を付ける。

> [!example]- 場面(創作)
> 1日1万件の会話を全部 AI に採点させたら、採点の費用がアプリ本体の費用を上回った。

**説明** — 規則は、届いた記録を条件と抜き取る割合で選び、採点係を動かす。採点係は複数の規則で使い回せる [E11]。採点の単位は1回のやりとり全体か1つの段のどちらかで、規則も同じ単位になる [E12]。保存時に過去の記録にもさかのぼって採点でき [E13]、点数や費用が決めた値を越えたら知らせを出せる [E14]。過去の記録を選んで一度だけ採点するまとめ採点もある [E15]。

| # | 原典の記述 | 確度 |
|---|---|---|
| E11 | Evaluator = どう採点するか(batch evaluation・online evaluation・prompt experiments で使う)。Rule = filters と sampling rate で incoming observations / traces を選び、evaluator を trigger。evaluator は rules をまたいで再利用可。LLM-as-a-Judge は default variable mapping を rule に合うデータで検証し、割り当てごとに上書き可 | 原典の記載 |
| E12 | Scope: Trace(trace messages を読み trace 全体を採点)/ Observation(1 operation。input・output・metadata・tool calls を使う)。rule は evaluator のテスト時に選んだ scope を使う | 原典の記載 |
| E13 | "Also run on past observations": preset または custom range で最大6か月・最大25,000 observations。開始前に推定 LLM コストを確認 | 原典の記載 |
| E14 | Add alert: Score threshold(Numeric / Boolean は1日平均、Categorical は1日の件数。code evaluator は最初に宣言した numeric・Boolean・categorical 出力を使い、最初が text なら不可)/ Cost threshold(LLM-as-a-Judge 個別、Evaluators ページで全体)。最大20件の関連 alert を表示 | 原典の記載 |
| E15 | Batch evaluation: Traces table で期間・条件を絞り、行を選んで Actions → Evaluate。LLM-as-a-Judge で使うには Langfuse v4 preview を有効化。新規データにリアルタイムで使うには Python SDK ≥ 4.7.0 / JS・TS SDK ≥ 5.4.0、OTEL 直送なら `x-langfuse-ingestion-version: 4` | 原典の記載(バージョン条件は取得時点) |

## ⑥ 出荷前の試験(実験)の組み立て

**一行で**: 試験問題の束(dataset)の各問を、試したい処理(task)に通して答えを採点する。全問を1回通したものが実験の1回(experiment run)。

> [!example]- 場面(創作)
> 新しい指示文と古い指示文のどちらが良いかで、チームの意見が割れた。同じ問題で比べた結果がどこにもない。

**説明** — 各問は入力と、任意で期待する答えを持つ [E16]。実験の回同士を並べて、新しい指示文で点が上がったか、どの入力で弱いかを見て、出すかどうかを決める [E17]。実験は画面からもプログラムからも走らせられ、OpenTelemetry で記録している場合は属性を付けて実験として束ねられる [E18]。試験問題は Langfuse に置くのを勧めるが必須ではない [E19]。

| # | 原典の記述 | 確度 |
|---|---|---|
| E16 | Dataset = test cases(dataset items)の集まり。Dataset item = input(試す場面)と任意の expected output。Task = 各 item に対して実行するアプリのコード。Evaluation Method = code evaluator・API/SDK の score・LLM-as-a-Judge。Score = 評価の出力。Experiment Run = dataset の全 items に task を1回実行したもの | 原典の記載 |
| E17 | run 同士を比べ、新しい prompt version で scores が上がったか、どの入力で苦戦するかを見て deploy を判断 | 原典の記載 |
| E18 | 実行方法: SDK(task・評価ロジックを完全制御)/ UI(dataset と prompt version を選ぶだけ、コード不要)/ OpenTelemetry(experiment attributes を span に付ける)。Langfuse 実行 × local dataset は未対応 | 原典の記載 |
| E19 | dataset を Langfuse で管理するのは optional だが推奨: ①同じデータでの実験同士を UI で比較表 ②本番・検証の traces から dataset を育てられる | 原典の記載(推奨) |

## ⑦ Wiki とのつながり

**一行で**: [[LLMオブザーバビリティ(トレースと評価)]] の、点数を付ける側の中身にあたる。製品は [[Langfuse]]。

**説明** — [[Harness engineering(AIの周りの指示とチェック)]] の「作業後の自動点検」を、AI アプリ自体の品質に当てはめたものとも読める(出典外の対応づけ)。AI に採点させる場合は、AI が聞き方に合わせて評価を曲げる性質([[迎合(Sycophancy)]])にも注意が要る(出典外)。原典が採点結果の sense-check を勧める [E10] のは、この点で妥当である。
