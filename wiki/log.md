# Log

追記専用の時系列ログ。`grep "^## \[" wiki/log.md | tail -5` で直近5件を確認できる。

## [2026-07-14] setup | Wiki 初期化

Karpathy の LLM Wiki パターンに基づきリポジトリを初期化。
スキーマ(CLAUDE.md)、index.md、log.md、ディレクトリ構造、/ingest・/lint コマンドを作成。

## [2026-07-14] setup | 重点領域セクション追加

CLAUDE.md にハイブリッド構成(ライフエリア7分類 + 今のフォーカス)を追加。
今のフォーカスは未設定。

## [2026-07-14] ingest | LLM Wiki v2 (rohitg00)

初のソース取り込み(raw/2026-07-14-llm-wiki-v2-rohitg00.md、強調点: 運用改善+技術知識の両面)。
作成: [[LLM Wiki v2 (rohitg00)]]、[[LLM Wikiパターン]]、[[agentmemory]]、[[LLM・AIエンジニアリング]]。index.md 更新。

## [2026-07-14] setup | Query発動規則を追加

CLAUDE.md のQuery操作に発動規則を追加: 知識に関する質問は記憶から直接答えず、必ず index.md 確認から始める。
発動漏れ(本日の会話で実際に発生)への対策。

## [2026-07-14] query | なぜwikiは5分類か(設計根拠)

初のanswersページ保存。ユーザーの質問「分類ディレクトリの設計根拠は?」への回答を蒸留。
作成: [[なぜwikiは5分類か(設計根拠)]]。index.md 更新。

## [2026-07-14] lint | index.md の手入力混入を除去

index.md 冒頭に混入した手入力文字を除去(Obsidian編集モードでの誤入力)。
再発防止として Obsidian のデフォルト表示を閲覧モードに設定。

## [2026-07-15] query | ベンダーロックインしない自作Wiki基盤の設計
「これの自作基盤、ベンダーロックインしない?」への回答を設計ドキュメント化。
中立化3案(A: AGENTS.md標準化 / B: 自作CLI+LLM差替 / C: 完全ローカル)を比較。
作成: answers/ベンダーロックインしない自作Wiki基盤の設計。更新: index.md

## [2026-07-15] query | 自作基盤の目的を明確化(業界変化への耐性)
真の目的=「LLM業界の変化に左右されずプロダクト価値を探索できる土台」を反映。
設計原則「所有層を厚く/LLMを薄い継ぎ目に隔離」「モデル進化を追い風化(raw不変×再生成)」を追記。
更新: answers/ベンダーロックインしない自作Wiki基盤の設計, index.md

## [2026-07-15] query | AIネイティブ価値探索基盤(前提の拡張)
前提を「Wikiの中立化」から「生成AI全般で新次元の価値提供を探索できる基盤」へ拡張。
統一原理(不変コア+再生成可能な派生物)・4層構成・閾値トリガー型仮説バックログ(H1個別即席アプリ/H2瞬時マルチモーダル)を定義。
作成: topics/AIネイティブ価値探索基盤。更新: answers/ベンダーロックインしない自作Wiki基盤の設計(位置づけ), index.md

## [2026-07-15] query | 仮説バックログ拡充+実験001(H1個別即席アプリ)
(a) H3/H4/H5 を登録(H6は見送り)。フォーカスは「意図的に絞らない」でCLAUDE.mdに記入。
(b) 実験001: 仕様→単一HTMLアプリを one-shot 生成→Chromium検証→一発成功。
コスト実測: Opus 4.8 ≈¥8.5/生成 — H1は小規模領域で既に成立圏と判定。
作成: lab/001-instant-app/(SPEC, app.html, RESULT)。更新: topics/AIネイティブ価値探索基盤, CLAUDE.md

## [2026-07-15] ingest | nextjsjp.org 主要機能ページ(計11ページ)

nextjsjp.org からトップページ + 主要機能ドキュメント10ページを取得し raw/ に保存(サブエージェント2並列で取得)。
作成: sources 11ページ、[[Next.js]]、[[nextjsjp.org]]、[[Turbopack]]、[[React Server Components]]、[[Server Actions]]、[[Cache Components]]。index.md 更新。
注記: 「データの取得」「アップグレードガイド」は WebFetch 不調のため curl + HTML→Markdown 変換で取得(各ソースページに取得ノートあり)。

## [2026-07-15] ingest | 名古屋市の家系ラーメン調査(Web検索+GoogleMaps手動確認)

Web検索(調査エージェント2体)+ユーザーのGoogle Maps手動確認(評価4.0以上・レビュー100件以上)で名古屋市内の家系店を調査、基準クリア7店を選定してrawに保存。
作成: sources/Web調査+GoogleMaps確認 名古屋市の家系ラーメン、topics/名古屋の家系ラーメン(巡礼リスト・実食記録の受け皿)、concepts/家系ラーメン(系譜分類)。index.md 更新。
注記: 店舗ごとのentityページは実食記録が溜まった段階で分割予定。Google評価の実数値は未記録。

## [2026-07-15] query | 名古屋家系の綺麗なスープと栄養価(推定比較)

巡礼7店からスープの綺麗さ・栄養価を推定比較(綺麗系=桜家、出汁濃度=ガチ家、両立候補=志)。実食での検証観点(乳化度・鶏油量・ゼラチン体感)も定義。
作成: answers/名古屋家系の綺麗なスープと栄養価(推定比較)。更新: topics/名古屋の家系ラーメン(相互リンク), index.md

## [2026-07-15] setup | 文章スタイル規約6ルールをスキーマに追加

Wiki 全ページ+チャット回答に適用する文章スタイルを CLAUDE.md に定義。
6ルール: ツリー型トップダウン(親=子の要約)/見出し・表でスキャン可能/専門用語は原語+一言注釈/論理接続の明示/温度感(具体で現場感)/冗長性の排除。
既存ページの書き直しはせず、次回更新時から新スタイルへ移行。

## [2026-07-16] query | LLMの原理を学ぶ論文リスト

「LLMの原理をナレッジ化したい」への回答をリーディングリスト化(モデル知識ベース、コア10本は読む順=ingest順)。
創発論争(Emergent Abilities vs Mirage)は⚠️矛盾ペアとして明記。読了状況欄(☐/📖/✅)付き。
作成: answers/LLMの原理を学ぶ論文リスト(コア10本+拡張12本)。更新: index.md

## [2026-07-16] ingest | Attention Is All You Need (arXiv:1706.03762)

初の論文 ingest(リスト#1、PDF 15ページ v7、強調指示: LLMへの系譜重視)。
作成: sources/Attention Is All You Need (2017)、concepts/Transformer、concepts/Attention機構、topics/LLMの原理(5段の因果の総説を新設)。
更新: answers/論文リスト(#1→✅)、topics/LLM・AIエンジニアリング(原理側/応用側の分担リンク)、index.md

## [2026-07-16] setup | Ingest手順に保存前スタイルチェックを追加+初回論文ingest 4ページを書き直し

初の論文 ingest で文章スタイル違反が発生(ラベル型見出し/セクション冒頭要約文の欠落/BLEU・FFN 等の初出注釈漏れ)。
原因: 生成後の照合工程が無く、論文体裁(読者は論文既読前提)に引っ張られた。対策として CLAUDE.md の Ingest 手順5に保存前チェック(①見出しは主張 ②冒頭文は子の要約 ③初出注釈)を追加。
書き直し: sources/Attention Is All You Need (2017)、concepts/Transformer、concepts/Attention機構、topics/LLMの原理

## [2026-07-16] ingest | BERT (arXiv:1810.04805)

リスト#2(PDF 16ページ v2、強調指示: 機構の理解重視 — MLM の 80/10/10、入力表現、fine-tuning 機構)。
作成: sources/BERT (2018)、concepts/事前学習とfine-tuning。NSP への RoBERTa の反証を⚠️後日談として記録。
更新: topics/LLMの原理(第2段着手)、concepts/Transformer(相互リンク)、answers/論文リスト(#2→✅)、index.md

## [2026-07-16] ingest | Attention Is All You Need 要約を機構重視に改訂

ユーザー指示「前回のも理解重視にして」を受け、#1 の sources ページを系譜重視から機構重視へ書き直し。
追加: √dk の導出、additive vs dot-product の勝敗理由、multi-head の射影機構、学習レシピ(warmup 4000・label smoothing 0.1)。系譜は要点のみに圧縮。
以後の論文 ingest は機構の理解重視をデフォルトとする。

## [2026-07-16] ingest | GPT-3 (arXiv:2005.14165)

リスト#3(本文40ページを2分割で読了、付録35ページは未読。強調: 機構重視デフォルト)。
作成: sources/GPT-3 (2020)、concepts/in-context learning(外/内2ループ構造、「学習か認識か」の未解決問題)。
更新: concepts/事前学習とfine-tuning(「事前学習→プロンプト」転換を統合)、topics/LLMの原理(第2段完了)、answers/論文リスト(#3→✅)、index.md

## [2026-07-16] ingest | Skills For Real Engineers (mattpocock/skills)

GitHub リポジトリ全文(40スキル)を raw/ に取得し、sources 1+entities 1(Matt Pocock)+concepts 4(Grilling / Wayfinder / スキルの書き方論 / 深いモジュール設計)を作成。
強調点はユーザー指定で「自分のスキル設計への転用」。[[LLM・AIエンジニアリング]] にエージェントスキル設計セクションを追加。

## [2026-07-16] setup | 文章スタイル ルール5(温度感)を削除

CLAUDE.md からルール5「温度感」をユーザー指示で削除し、6ルール→5ルールに再編。
旧ルール6(冗長性の排除)内の温度感への参照と、Ingest 手順5の「6ルール」表記もあわせて修正。

## [2026-07-23] query | LLM Wikiパターンの系譜(発想の源)を統合

チャットでの「発想の源は?」への回答を [[LLM Wikiパターン]] に系譜セクションとして統合。
Memex(1945)→Wiki/Wikipedia→PKMブーム→Karpathyの転回(保守労働のボトルネック特定)の4段階。index.md 更新。

## [2026-08-25] lint | 全50ページ点検 — 矛盾1・表記ゆれ1・リンク欠落4を修正

構造面(index整合・frontmatter・完全孤立ページ)は問題ゼロ。fetch デフォルトキャッシュの記述矛盾を解消([[Cache Components]] の表を v14/v15 で精緻化)、revalidateTag 表記を統一。
相互リンク追加: nextjsjp.org→トップページ(準孤立解消)、データの取得→[[Cache Components]]、[[Grilling(質問駆動アライメント)]]→Wayfinder(逆リンク)、ServerコンポーネントとClientコンポーネント→[[Server Actions]]。
未対応の提案: 赤リンク [[スケーリング則]](5ページ)/[[RLHF]](2ページ)は論文リスト #4・#8 の ingest で解消予定。Wiseman entity ページは見送り。

## [2026-08-25] ingest | Scaling Laws (arXiv:2001.08361)

リスト#4(本文19ページ、/loop によるバッチモード・機構重視デフォルト)。赤リンクだった[[スケーリング則]]を概念ページ化し、5ページからの参照が解決。
作成: sources/Scaling Laws (2020)、concepts/スケーリング則。
更新: topics/LLMの原理(第3段前半を執筆+「現在地」見出しと表のズレを修正)、answers/論文リスト(#4→✅)、index.md

## [2026-08-25] ingest | Chinchilla (arXiv:2203.15556)

リスト#5(本文15ページ、/loop バッチモード・機構重視)。#4 で立てた⚠️後日談フラグ2箇所(Scaling Laws・スケーリング則)を「解決済の矛盾」として更新。
作成: sources/Chinchilla (2022)(Kaplan 誤りの機構=LRスケジュール固定バイアス、3手法の一致、20トークン/パラメータ)。
更新: concepts/スケーリング則(配分則を上書き)、topics/LLMの原理(第3段の配分確定)、answers/論文リスト(#5→✅)、index.md

## [2026-08-25] ingest | Emergent Abilities (arXiv:2206.07682)

リスト#6(TMLR 版本文11ページ、/loop バッチモード・機構重視)。#7 と論争ペアのため、概念ページは⚠️フラグ付きで先行作成し #7 で統合予定。
作成: sources/Emergent Abilities (2022)、concepts/創発(Emergent Abilities)(指標マスク説=#7 論争の種を明記)。
更新: topics/LLMの原理(第3段後半に創発を追加)、answers/論文リスト(#6→✅)、index.md

## [2026-08-25] ingest | Are Emergent Abilities a Mirage (arXiv:2304.15004)

リスト#7(本文9ページ+付録、/loop バッチモード・機構重視)。#6 との論争を concepts/創発 に対照表で統合し、⚠️フラグ3箇所を解決(結論: 未決着だが蜃気楼側の証拠が厚い)。
作成: sources/Are Emergent Abilities a Mirage (2023)(Accuracy≈p^L の数理モデル、92%が2指標、視覚での人為誘発)。
更新: concepts/創発(論争対照表)、sources/Emergent Abilities (2022)、topics/LLMの原理(第3段完了)、answers/論文リスト(#7→✅)、index.md

## [2026-08-25] ingest | InstructGPT (arXiv:2203.02155)

リスト#8(本文20ページ、/loop バッチモード・機構重視)。最後の赤リンク [[RLHF]] を概念ページ化して解決。事前学習とfine-tuning の保留フラグ(#8 ingest 後に更新)も解決。
作成: sources/InstructGPT (2022)(3段パイプラインの分業機構、RM 損失=選好の対数オッズ、alignment tax と PPO-ptx)、concepts/RLHF。
更新: topics/LLMの原理(第4段を執筆)、concepts/事前学習とfine-tuning、concepts/創発、sources/Emergent Abilities (2022)、answers/論文リスト(#8→✅)、index.md

## [2026-08-25] ingest | Chain-of-Thought (arXiv:2201.11903)

リスト#9(本文9ページ、/loop バッチモード・機構重視)。第5段(推論)を執筆、5段の因果が全段揃った(総集編 #10 を残すのみ)。
作成: sources/Chain-of-Thought (2022)(アブレーション消去法=式でも計算量でも知識活性化でもなく逐次分解が効く)、concepts/Chain-of-Thought。
更新: topics/LLMの原理(第5段を執筆)、answers/論文リスト(#9→✅)、index.md

## [2026-08-25] ingest | Llama 3 (arXiv:2407.21783) — コア10本 完走

リスト#10・最終回(本文18ページ=概要・事前学習・事後学習を精読、評価章は概要のみ。/loop バッチモード・機構重視)。
作成: sources/Llama 3 (2024)(3レバー、データ整備工程、α=0.53 で Chinchilla 追認、PPO→DPO)。
更新: topics/LLMの原理(総集編セクション=5段×Llama 3 実装の対応表。**コア10本の ingest 完了**)、concepts/RLHF(DPO 後日談)、concepts/スケーリング則(実務の現在形)、answers/論文リスト(#10→✅)、index.md
/loop での連続 ingest(#4〜#10、7本)はこれで終了。拡張12本は必要時に個別 ingest する。

## [2026-12-02] ingest | 認証認可 骨格10本(ASVS 5.0〜Zanzibar)

一次ソース性・最新性(2026-12-02 時点)を検証した10本を raw/ に保存しバッチ ingest(サブエージェント5体で要約下書き→統合・スタイルチェック。強調: 攻撃と対策の機構)。
作成: sources 10本、concepts 5本(Passkey(WebAuthn)/OAuth 2.0/OpenID Connect/セッション管理/認可モデル(RBAC・ABAC・ReBAC))、topics/認証・認可の安全な組み込み、answers/認証認可を学ぶ一次ソースリスト(骨格10本+拡張)。
更新: topics/LLM・AIエンジニアリング(AI エージェント認可の問い)、index.md。⚠️ 矛盾を明記: Implicit grant の扱い、パスワード最低長、ロックアウト閾値、同期型 Passkey と AAL3。

## [2026-12-02] setup | 文章スタイルを「問いと答え型」に改訂+認証認可17ページ書き直し

旧スタイル(ツリー型+一言注釈)で書いた認証認可ページが「用語の説明が分かりにくい」との指摘を受け、5案(既知語+リンク/たとえ/シナリオ/問いと答え/原理導出)を IT・グルメの2題材で試作比較。ユーザーが問いと答え型+全体像の図を選定し、CLAUDE.md の文章スタイル・Ingest 手順5・Lint 項目を改訂。
共通用語表を作って認証認可の17ページ(topic 1・concepts 5・sources 10・answer 1)を新スタイルで書き直し(全ページに「要するに何?」・問いの見出し、answer 以外に図。⚠️ 矛盾は全件維持)。他のページは /lint で順次移行する。

## [2026-12-02] lint | 旧スタイル59ページを「問いと答え型」へ一括移行

ユーザーの依頼で、未移行の全59ページ(sources 27・concepts 18・entities 5・topics 4・answers 5)を新スタイルで書き直した(サブエージェント9体で分担→統合チェック)。全ページに「要するに何?」・問いの見出し・関連行を付け、answer 2件以外に mermaid 図(57枚、構文パース全件 OK)。wikilink 切れ 0、⚠️ 注記は全件維持(BERT・創発は同じ論争の重複表示を「⚠️ 矛盾:」1か所に統合)。
事実修正: Chinchilla「予算2倍→モデル・データとも2倍」を原典どおり「モデル2倍ならデータも2倍」に訂正。原典照合で Next.js 系4ページの記述を補正。出典外の補足には「(出典外)」を付記。index.md の更新日を更新。

## [2026-12-03] ingest | 日本三名泉(草津・有馬・下呂)Web調査

調査エージェント4体(共通論点・草津・有馬・下呂)で一次資料中心に調査し、`raw/Web調査 日本三名泉 草津・有馬・下呂 (2026-12-02取得).md` に統合。ユーザー指示: 対象は三名泉のみ、観点は泉質と効能・歴史・旅行実用、旅行計画の比較表を厚く、人物ページは作らない、入浴の安全は泉質ページに含める、公開可。
作成: topics/日本三名泉、entities/草津温泉・有馬温泉・下呂温泉、concepts/泉質・温泉の適応症と禁忌症、sources/Web調査 日本三名泉 草津・有馬・下呂(計7ページ)。主な ⚠️ 矛盾: 羅山の典拠の書名と万里との年代差(国交省「約200年」→原典では約130年)、草津の時間湯の現況、有馬「海水の2倍」、下呂の pH・湧出量。

## [2026-12-03] ingest | ソフトウェア開発の自律レベル(Berkeley RDI・Paradev)

Web 調査で見つけた2記事を取得して raw/ に保存(superset.sh は paradev.com へ転送されていた)。ユーザー指示: Level III(需要の自律=AI が作るものを決める)を厚く、公開可。
作成: sources/When Coding Stops Being the Bottleneck (Berkeley RDI 2026)・The self-driving software factory (Paradev 2026)、concepts/ソフトウェア開発の自律レベル。更新: topics/LLM・AIエンジニアリング(⑤の問いを追加)・AIネイティブ価値探索基盤(統一原理と Berkeley 予測の一致)。⚠️ 矛盾: 業界の現在地(Paradev「F3≒Level I」vs Berkeley「Level I の手前」)。
