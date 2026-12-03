---
type: source
created: 2026-07-16
updated: 2026-12-02
tags: [技術, LLM, AIエージェント]
sources: ["raw/github.com mattpocock skills (2026-07-16取得).md"]
---

# Skills For Real Engineers (mattpocock skills)

> **要するに何?** — AI にプログラムを書かせるときに起きがちな4つの失敗を、昔からある開発の名著の教えで防ぐための指示書集である。作者 [[Matt Pocock]] が毎日の仕事で使っているものを公開しており、小さく・自分で改造でき・組み合わせられることを売りにしている。

```mermaid
flowchart LR
  F1["① 頼んだ意図とズレる"] --> R1["一問一答で質問攻めにする"]
  F2["② 説明が長すぎる"] --> R2["共通の言葉を記録する"]
  F3["③ 書いたものが動かない"] --> R3["確かめる手順を先に書く"]
  F4["④ 中身が絡まり合う"] --> R4["入口を小さく、中身を隠す部品にする"]
```

## そもそも何のソース?

AI にプログラムを書かせる道具(AI コーディングエージェント)に渡す、使い回せる指示書(スキル)の集まりである。計40本で、推奨セットは22本(開発17 + 生産性5)。
- 取得元: https://github.com/mattpocock/skills(コミット e9fcdf9、2026-07-14 時点)
- 配布は2系統: skills.sh(コピーして自分で改造する)と Claude Code plugin(読み取り専用で、自動更新を受け取る)

## なぜ作られたの?

作業の進め方まるごとを枠にはめる重量級の道具(GSD・BMAD・Spec-Kit)への対抗である。README はこれらを「プロセスがユーザーを所有する」と批判し、**小さく・改造可能・合成可能**なスキルで、古典的な開発の原則を AI の運用に翻訳する。README は「AI 時代こそソフトウェアエンジニアリングの基礎が効く」と言い切る。

## AI はどんな失敗をして、何で防ぐの?

4つの失敗それぞれに名著を引き、処方箋となるスキルを対応させている(図①〜④)。

| 失敗 | 処方箋スキル | 根拠の古典 |
|---|---|---|
| ① 意図とズレたものを作る | `/grill-me` → [[Grilling(質問駆動アライメント)]] | Thomas & Hunt『The Pragmatic Programmer』"No-one knows exactly what they want" |
| ② 説明が冗長すぎる | `/grill-with-docs`(共通の言葉を CONTEXT.md というファイルに溜める) | Eric Evans『Domain-Driven Design』 |
| ③ 書いたコードが動かない | `/tdd`(わざと失敗する確認用テストを先に書き、通るまで直す往復(red-green ループ)を、テスト1本ずつ最後まで通して進める(vertical slice)) | Kent Beck『Extreme Programming Explained』 |
| ④ 構造が崩れて絡まり合う | `/improve-codebase-architecture` → [[深いモジュール設計(Deep Modules)]] | John Ousterhout『A Philosophy of Software Design』 |

## 「説明が冗長」は、共通の言葉でどう直るの?

長い説明が一言で済むようになる。プロジェクトの全員が同じ意味で使う言葉(ubiquitous language)を決めておくからである。例えば「コースのセクション内のレッスンが『実体化』される(ファイルシステム上の場所を得る)ときに問題がある」が、共通の言葉ができた後は「materialization cascade に問題がある」の一言になる。効果は冗長さの削減にとどまらず、命名の一貫性、コードの探しやすさ、AI が考える途中で使う文字量(thinking トークン)の節約まで及ぶ。

## スキルは誰が起動するの?

「誰が起動できるか」の1軸で2層に分かれ、役割が非対称になっている。
- **利用者がタイプしたときだけ動くもの(user-invoked)**(例 `/grill-me` `/wayfinder`): 段取りを組む役。AI が読んでいる文章の枠(コンテキスト)を使わない代わりに、利用者が存在を覚えておく負担を払う
- **AI が自分の判断でも起動するもの(model-invoked)**(例 `/tdd` `/grilling`): 使い回せる規律の本体。スキルの説明文が常にコンテキストに載る

## スキル同士はどう呼び合うの?

user-invoked から model-invoked は呼べるが、user-invoked 同士は呼ばない。増えすぎた user-invoked は、他のスキルを案内する束ね役のスキル(router スキル、`/ask-matt`)でまとめる。この設計の背景にある「コンテキストを食う負担(context load)と、利用者が覚える負担(cognitive load)の損得」は [[スキルの書き方論(Writing Great Skills)]] で体系化されている。

## 目玉の考え方は何?

4つあり、それぞれ個別ページに切り出した。
1. [[Grilling(質問駆動アライメント)]] — 一問一答の質問攻めで、AI との意図のズレを潰す。本体はわずか843バイト
2. [[Wayfinder(決定駆動プランニング)]] — 1回の作業に収まらない大きな計画を、課題管理ツール上の「決めるべきこと」のチケット群に分解する。「実装せず決定だけを積む」
3. [[スキルの書き方論(Writing Great Skills)]] — スキルの書き方そのものの体系。毎回同じ手順を踏むこと(予測可能性)を根の価値とし、6つの失敗パターンを診断の言葉にする
4. [[深いモジュール設計(Deep Modules)]] — Ousterhout の「小さな入口の奥に多くの処理を隠す部品」論を、AI と共有する用語集として実装したもの

## この Wiki とはどう関係するの?

「作業のたびに AI の記憶が消える」という同じ問題への別解である。[[LLM Wikiパターン]](Karpathy)は知識を Wiki ページに複利で溜める。Pocock の業務用語を整理するスキル(domain-modeling)は、言葉(CONTEXT.md)と、覆しにくい設計判断の記録(ADR = Architecture Decision Record)に圧縮する。したがって両者は競合せず、この Wiki の concepts/ は CONTEXT.md 相当、answers/ は ADR 相当と読み替えられる。

## 効果は確かめられているの?

確かめられていない。
⚠️ 留意: 本ソースは著者個人の実践知であり、効果の定量評価はない。「ニュースレター読者約6万人」という普及度はあるが、各スキルの有効性は自分の運用で検証すべき。

## 関連

[[Matt Pocock]] / [[Grilling(質問駆動アライメント)]] / [[Wayfinder(決定駆動プランニング)]] / [[スキルの書き方論(Writing Great Skills)]] / [[深いモジュール設計(Deep Modules)]] / [[LLM Wikiパターン]]
