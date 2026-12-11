---
type: concept
created: 2026-12-04
updated: 2026-12-04
tags: [学習, LLM, 技術]
sources: ["raw/2026-12-04-cognitive-debt-kosmyna-arxiv-2506.08872.pdf", "raw/2026-12-04-skill-formation-shen-arxiv-2601.20245.pdf", "raw/pmc.ncbi.nlm.nih.gov Generative AI without guardrails can harm learning (2026-12-04取得).md", "raw/2026-12-04-metacognitive-laziness-fan-arxiv-2412.09315.pdf", "raw/2026-12-04-cognitive-ease-stadler-chb-2024.pdf", "raw/2026-12-04-critical-thinking-lee-chi-2025.pdf", "raw/2026-12-04-cognitive-offloading-gerlich-societies-2025.pdf"]
---

# 認知負債(Cognitive Debt)

> **要するに何?** — AI に考える作業を任せると、その場は楽で成果も良くなる。しかし自分で考える機会が減るので、力が育たず、後で AI なしで困る。この「今の楽を後で払う」構図を、借金にたとえた言葉である。7本の研究は、どれも「成果は上がるのに、本人の力は上がらない(下がる)」という同じ形を示している。

```mermaid
flowchart LR
  A["① AI に<br/>考えを任せる"] --> B["② その場は楽<br/>成果も上がる"]
  A --> C["③ つまずく・組み立てる<br/>経験が減る"]
  C --> D["④ 力が育たない<br/>覚えていない"]
  D --> E["⑤ AI なしで困る<br/>AI の誤りも見抜けない"]
  E -.->|"さらに頼る"| A
```

## 言葉はどこから来たの?

MIT の Kosmyna らが2025年の作文実験で名づけた([[Your Brain on ChatGPT (Kosmyna 2025)]])。
- 定義: AI のような外部の仕組みに繰り返し頼ることで、自分で考えるための骨の折れる働きが置き換わる状態。短期には手間を先送りでき、長期には問う力・操作されにくさ・創造性の低下で払う
- プログラムの手抜きが後で修正の手間として返ってくる「技術的負債」をもじった言葉(出典外)
- 近い言葉: 考える作業を外部の道具に任せること(認知的オフロード)、自分の学び方の見張りを AI に任せきりにすること(メタ認知の怠惰、[[Beware of Metacognitive Laziness (Fan 2025)]])

## 本当に起きるの?

くじで分けた実験4本が、どれも「AI ありの成果は上がるが、AI なしの力は上がらないか下がる」を示しており、起きると見てよい。
| 研究 | 対象 | AI ありの成果 | AI なしの力 |
|---|---|---|---|
| [[Generative AI without guardrails can harm learning (Bastani 2025)]] | 高校生約1,000人・数学 | 練習 +48% | テスト −17% |
| [[How AI Impacts Skill Formation (Anthropic 2026)]] | 開発者52人・新しいライブラリ | 速さは変わらず | テスト −15.4ポイント |
| [[Beware of Metacognitive Laziness (Fan 2025)]] | 大学生117人・作文 | 作文の点が最大の伸び | 知識・応用は差なし |
| [[Cognitive ease at a cost (Stadler 2024)]] | 大学生91人・調べ物 | 頭の負担が軽い | 根拠が浅い |
- 査読済みで最も強い根拠は Bastani(PNAS)。Anthropic は査読前だが事前登録あり
- 「認知負債」の名づけ親の Kosmyna は査読前・少人数で、脳波の結果は仮説として扱う

## なぜ起きるの?

自分でつまずき、組み立てる経験が、学びの材料そのものだからである(図③)。研究ごとに見た面が違う。
- **つまずきが消える**: AI ありの人はエラーに出会う回数が3分の1。差が最大だったのはデバッグ力([[How AI Impacts Skill Formation (Anthropic 2026)]])
- **読まずに写す**: 生徒は AI の計算ミスにすら気づかず写していた。著者は「松葉杖」と呼ぶ([[Generative AI without guardrails can harm learning (Bastani 2025)]])
- **組み立てる努力が減る**: 学びにつながる「良い負担」まで消えた([[Cognitive ease at a cost (Stadler 2024)]])
- **AI との往復に閉じる**: 資料や課題の指示に戻らなくなった([[Beware of Metacognitive Laziness (Fan 2025)]])

## 本人は気づけるの?

気づけない。これが負債を膨らませる(図⑤の点線)。
- 普通の AI を使った高校生は、点が下がったのに「学びが減った」と感じていなかった([[Generative AI without guardrails can harm learning (Bastani 2025)]])
- 仕事で AI を信じている場面ほど、人は答えを確かめなかった([[The Impact of Generative AI on Critical Thinking (Lee 2025)]])
- 確かめるには分野の知識が要るのに、その知識が AI 任せで育たない、という循環になる(出典外の統合)

## AI を使えば必ず負債になるの?

ならない。使い方で決まることが、2本の実験で確かめられている。
- 答えを渡さずヒントだけ出す AI では、テストの害がほぼ消えた([[Generative AI without guardrails can harm learning (Bastani 2025)]])
- AI に説明や考え方を求めた人はテストが 65〜86% で、丸投げ・修正任せの人(24〜39%)を大きく上回った([[How AI Impacts Skill Formation (Anthropic 2026)]])
- 自分で書いた後に AI を使った人は、脳のやり取りが強まった([[Your Brain on ChatGPT (Kosmyna 2025)]]、仮説段階)

## 負債を避けるには、どう使えばいいの?

「答え」ではなく「理解」を AI に求め、ときどき AI なしで力を測ることである。以下は7本の結果からまとめた使い方で、原典が直接勧めたものではない(出典外)。
| 避ける使い方 | 代わりの使い方 | 根拠 |
|---|---|---|
| 最初に「答えは?」と聞く | 先に自分で解き・書き、詰まった所だけ聞く | Bastani / Kosmyna |
| コードを書かせて貼るだけ | 書かせたら、理解を確かめる質問をしてから使う | Anthropic |
| エラーを AI に直させる | エラーはまず自分で読む | Anthropic |
| AI の要約1つで判断する | 自分で観点を並べ直し、元の資料に戻る | Stadler / Fan |
| 「できた感」で学べたと判断する | ときどき AI なしでやって力を測る | Bastani |
| AI を信じて確かめない | 分野の基礎知識を自分で持ち続ける | Lee |

## まだ分かっていないことは?

次の4つである。
- 長期(数か月〜数年)で負債が本当に積み上がるのか。どの研究も1時間〜4か月しか見ていない
- 自分で手順を進める AI(エージェント)では、もっと悪くなるのか。Anthropic の著者はそう推測している
- ⚠️ 矛盾: 回を追って脳のやり取りが弱まるのは、負債なのか、慣れて効率化しただけなのか(Kosmyna 自身が両方の解釈を書いている)
- 相関の調査([[AI Tools in Society (Gerlich 2025)]])は報道でよく引かれるが、表の数値が食い違うなど品質に問題がある。因果の根拠には使わない

## 関連

[[LLM・AIエンジニアリング]] ⑦ / [[迎合(Sycophancy)]](AI が合わせてくるので、確かめない人ほど誤りを受け入れる)/ [[ソフトウェア開発の自律レベル]](人が審査する段階ほど、審査する力が要る)
