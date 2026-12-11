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

## [2026-12-03] ingest | 強み診断と向き不向きの可視化(英語記事8本)

Web 調査(英語圏)で選んだ8本を取得して raw/ に保存(取得失敗なし)。ユーザー指示: 本文取得済の8本、可視化手法・科学的妥当性・強みの裏面・取扱説明書の4観点すべてを厚く、公開可。
作成: sources 8(Scientific American・BPS・VIA・Gallup×3・Working Genius・First Round)、concepts/Big Five(性格の5因子)・強みの使いすぎ(強みの裏面)・エネルギーマップ(向き不向きの可視化)・自分の取扱説明書(User Manual)、topics/強み診断と向き不向きの可視化(計13ページ)。⚠️ 矛盾: Gallup 製品ページと手順記事の強調点、VIA と BPS の弱点の見方、SciAm 記事と元レポートの改善幅(38%/36%)。事前調査の「Gallup が盲点は非科学的と認めた」は本文で確認できず未確認とした。

## [2026-12-04] ingest | LLM の迎合と自己一貫性バイアス(論文2本)

チャットでの論文調査(自己追従性)から、迎合側 Sharma+ 2023(arXiv:2310.13548)と自己固執側 Kumaran+ 2025(arXiv:2507.03120)の PDF を取得して raw/ に保存。ユーザー指示: 仕組みに加えて使う側の実践的な教訓も厚く、概念ページ2つで合意、公開可。
作成: sources/Towards Understanding Sycophancy (2023)・Change of Mind in LLMs (2025)、concepts/迎合(Sycophancy)・自己一貫性バイアス(選択支持バイアス)。更新: concepts/RLHF(副作用)、topics/LLMの原理(④の副作用)・LLM・AIエンジニアリング(⑥ 聞き方)。⚠️ 矛盾: 「本当に?」で正答を撤回する報告と、自分の答えが見えると固執する報告(条件差があり断定せず)/迎合の定義の範囲。

## [2026-12-04] ingest | LLM の認知負債(論文7本)

チャットでの論文リストアップを受け、Kosmyna 2025(arXiv:2506.08872)・Shen & Tamkin 2026(arXiv:2601.20245)・Fan 2025(arXiv:2412.09315)・Stadler 2024(CHB)・Lee 2025(CHI)・Gerlich 2025(Societies 訂正版)の PDF と、Bastani 2025(PNAS、PMC 版本文を HTML→テキスト)を raw/ に保存し、サブエージェント5体で精読して一括取り込み。ユーザー指示: 仕組み+使う側の教訓を厚く、公開可。
作成: sources 7本、concepts/認知負債(Cognitive Debt)。更新: topics/LLM・AIエンジニアリング(⑦ 頼っても力を落とさない・未解決の問い)。⚠️ Gerlich は表間の相関値の食い違いなど品質問題があり、チャットでの「質の高い論文」評価を格下げ/Kosmyna の脳活動低下は負債か効率化か著者自身が両論併記/Anthropic の6型のうち2型の点数対応は図から確定できず。

## [2026-12-04] ingest | The Coasean Singularity (NBER 2025)

チャットでの「AIエージェントによる新たな付加価値」論文・記事調査(3系統・28件)から重要3本を選び、1本目として NBER w34468 の PDF を取得して raw/ に保存。ユーザー指示: 取引費用と閾値の機構・新しい市場設計・副作用と規制を厚く、公開可。
作成: sources/The Coasean Singularity (NBER 2025)、concepts/取引費用(Transaction Costs)。更新: topics/AIネイティブ価値探索基盤(使う側の閾値の問いを追加)。⚠️ 論文の「エージェントは人の仲介者より価格決定力が弱い」は、次に取り込む Sequoia の成果課金論と緊張関係の可能性(取り込み時に確認)。

## [2026-12-04] ingest | Services The New Software (Sequoia 2026)

重要3本の2本目。記事本文を HTML→テキストで raw/ に保存。ユーザー指示: 知能と判断の仕組み・外注から入る戦略・9市場の機会マップ・既存企業のジレンマをすべて厚く、公開可。
作成: sources/Services The New Software (Sequoia 2026)、concepts/仕事を売るAI(Services-as-Software)。更新: sources/The Coasean Singularity (NBER 2025)・concepts/取引費用(Transaction Costs)・topics/AIネイティブ価値探索基盤(稼ぎ方の問いを追加)。⚠️ 矛盾: 人件費予算を取れる(Sequoia)vs 価格決定力は弱い(NBER)/記事内で「一覧で最大の市場」が2つあり表の数字とも不整合。

## [2026-12-04] ingest | The GenAI Divide (MIT NANDA 2025)

重要3本の3本目。報告書 PDF(第三者サイト mlq.ai 掲載の v0.1 版、MIT 公式の置き場所は未確認)を raw/ に保存。ユーザー指示: 学習の欠如の仕組み・価値の出どころ・成功する買い手と売り手・質と利益相反の注意をすべて厚く、公開可。
作成: sources/The GenAI Divide (MIT NANDA 2025)、concepts/学習の欠如(Learning Gap)。更新: sources/Services The New Software (Sequoia 2026)・concepts/仕事を売るAI(Services-as-Software)・topics/AIネイティブ価値探索基盤(価値にならない場合の問いを追加)。⚠️ 原典精読で事前調査の誤り2点を訂正(調査方法の規模、「95%は失敗率ではない」)/報告書内で予算割合 70%と50%、業界数 8と9 が不一致/著者が自分たちの基盤 NANDA を推す利益相反。

## [2026-12-04] setup | 強みの活用・待機リスト対照を公開に切替

ユーザー承認により2ページを .publishignore から外し、本文の非公開ページへのリンクを出典の平文表記に置換(同期スクリプトの漏れ検査を通すため)。公開ページ(強みの使いすぎ、強み診断と向き不向きの可視化、エネルギーマップ、自分の取扱説明書)から強みの活用へリンク、強み診断に問い「知った強みは、日々どう使えばいいの?」を追加。既存の漏れを発見: 強み診断の関連欄が非公開の計画的偶発性理論にリンク(未修正)。

## [2026-12-04] ingest | Building LangGraph (LangChain 2025)

チャットでの「LangGraph を全体から理解する公式リソース」調査を受け、設計ブログの本文を Web から取得して raw/ に保存し、取り込んだ。方針は既定の機構重視、公開可。
作成: sources/Building LangGraph (LangChain 2025)、concepts/Pregel実行モデル(BSP)、entities/LangGraph、answers/LangGraphを学ぶ公式リソースリスト(16本)。更新: topics/LLM・AIエンジニアリング(⑧本番で動かす土台を追加)。⚠️ 記事中の LangGraph Platform が取得時点の製品一覧にない(改名か統合かは未確認)/規模に強いという主張は計測データなし。

## [2026-12-04] setup | topic 新設: AIエージェントによる価値創造

ユーザーの「Topics にないのはなぜ?」を受け、3本の取り込みを探索基盤への追記だけで済ませていた判断を見直し、分野の総説として独立 topic を新設(ユーザー承認)。
作成: topics/AIエージェントによる価値創造。更新: topics/AIネイティブ価値探索基盤(追記3問を示唆3点の1問に圧縮し新 topic へ委譲)、関連 sources 3本・concepts 3本に相互リンク。未取込の調査候補を「次に取り込む候補」として記載。

## [2026-12-04] setup | 計画的偶発性理論・セレンディピティ・弱い紐帯を公開に切替

強み診断の総説(公開)から非公開の計画的偶発性理論へのリンクが同期の漏れ検査に掛かる問題を、ユーザー判断で「概念3つだけ公開」により解消。運の3機構と Deep Research の要約は非公開のまま残し、3ページ内のそれらへのリンクと raw パスを平文表記に置換。公開ページ全体の漏れ検査を通過。

## [2026-12-05] ingest | 開発プロセスの合理化(英語圏の実務資料3本)

英語圏の実務資料の調査(2026年12月時点)から、おすすめの3本を取得して raw/ に保存した。対象は martinfowler.com の Harness engineering、dora.dev の AI 7能力ページ群(レポート本体 PDF は登録制のため未取得)、arXiv 2607.01904 v4 の本文抜粋。ユーザー指示: 「指示と点検の対」と「点検で捕まらない限界」を強調、この Wiki への当てはめ節あり、公開可、topic 新設。
作成: sources/Harness engineering for coding agent users (Böckeler 2026)・sources/DORA AI Capabilities Model (2025)・sources/AI Writes Faster Than Humans Can Review (CMU 2026)、concepts/Harness engineering(AIの周りの指示とチェック)、topics/開発プロセスの合理化。更新: topics/LLM・AIエンジニアリング(⑥を追加)・concepts/ソフトウェア開発の自律レベル(詰まり所に CMU の実データ)。⚠️ 矛盾: AI と配信の不安定さ(DORA)vs 品質の大まかな指標は不変(CMU)/遅くなる(METR、未取込)vs 速くなる(CMU)。

## [2026-12-05] setup | 開発プロセスの合理化ブランチを main に統合

クラウドセッションで作られた未マージブランチを main と統合。topics/LLM・AIエンジニアリング で両側が「⑥」を使っていたため、main 側(⑥迎合・⑦認知負債・⑧LangGraph)を維持し、本ブランチの「任せた結果を信頼する仕組み(ハーネス設計)」を ⑨ に振り直した。index/log は両側の追記を残して統合。

## [2026-12-11] ingest | Langfuse(トップページ+公式ドキュメント2本)

https://langfuse.com/ と、深さを補う公式ドキュメント2本(良いトレースの条件・評価の基本概念)を Markdown 版で raw/ に保存して取り込み。ユーザー指示: 製品ページだけでは浅いのでドキュメントを追加取得(案 b)。公開可。
作成: sources/Langfuse トップページ・sources/What does a good trace look like (Langfuse)・sources/Evaluation Core Concepts (Langfuse)、entities/Langfuse、concepts/LLMオブザーバビリティ(トレースと評価)。更新: topics/LLM・AIエンジニアリング(⑧に記録と採点の問い、④に未解決の問いを1つ追加)、entities/LangGraph(LangSmith の代替として Langfuse)。

## [2026-12-11] setup | index を分野→種類の2段に再編

148ページが種類別5区分に平らに並び(Sources 77件・Concepts 50件)、目的のページに辿り着きにくいとのユーザー指摘を受け、3案からユーザーが「分野→種類」を選択。分野見出しの下に Topics→Concepts→Entities→Sources→Answers、長い区分は topic ごとの小見出しで束ねた。CLAUDE.md の index 規約を改訂。

## [2026-12-11] setup | index を折りたたみ型に再設計

「分野→種類」の2段は見出しが3段に重なり見にくい、とのユーザー指摘。4案(入口型/テーマ別リンク集/折りたたみ型/Bases の自動表)を実データで試作し、ユーザーが折りたたみ型を選定。分野ごとにテーマを Obsidian の折りたたみ枠に入れ、枠内は総説→概念→製品・人物→資料→回答。要約と更新日は全文を維持。CLAUDE.md の index 規約を改訂。

## [2026-12-11] setup | 文章スタイルを「説明+台帳の二層型」に改訂(試行)

問いと答え型は日常語への言い換えで原典の用語・数値が落ちる、とのユーザー指摘。自作5案は軸が1本で偏るとの指摘を受け、私の推奨を伏せた6体のエージェントに独立に試作させ(3体は自由、3体はくじで型を割当)、伏せ名で比較。ユーザーが P(辞書型の見出し)・R(流れる説明)・T(図と台帳の番号参照)・U(場面)を評価し、統合案を試行採用。CLAUDE.md の文章スタイル節を改訂し、本日の Langfuse 5ページを新スタイルで書き直した。所見: 自由に作った3体すべてが独立に「読む層+事実の層」の二層に収束。

## [2026-12-11] setup | 場面(ユースケース)を必須化

改訂直後の5ページで場面が3節にしかなく「ユースケースが消えた」とユーザー指摘。原因は統合時に私が場面を任意にしたこと。3案からユーザーが「全ての中身の節に必須」を選択。CLAUDE.md の規約を改め、Langfuse 5ページに場面を30個追加。

## [2026-12-11] setup | 場面を「各ページに1つ以上」に変更

全節必須(A)からユーザーが B に変更。冒頭か最も想像しにくい節に1つ以上置く。Langfuse 5ページは各1つ(トップページ④・良いトレース③・評価②・Langfuse⑥・LLMオブザーバビリティ①)を残し、ほかの場面28個を削除。CLAUDE.md の規約を更新。

## [2026-12-11] setup | 場面(ユースケース)を一旦廃止

ユーザー判断で場面を一旦なしに。Langfuse 5ページに残っていた場面5個を削除し、CLAUDE.md の型から場面の項目を外した(再導入の可能性あり。試作は scratchpad に退避済み)。

## [2026-12-11] setup | /restyle コマンドを追加

旧スタイルのページをテーマ単位で二層型に書き直すスラッシュコマンド `.claude/commands/restyle.md` を追加。別セッションから `/restyle <テーマ名>` で実行する。lint の旧スタイル項目は残数報告+/restyle 案内に変更。

## [2026-12-11] setup | 文章スタイルの二層型を取り消し、問いと答え型に戻す

ユーザー判断で二層型(12-11 試行)を取り消し。CLAUDE.md の文章スタイル節・ingest 失敗パターン・lint 項目を 12-02 の問いと答え型に戻し、二層型専用の `/restyle` コマンドを削除。Next.js 17ページの書き直し(PR #31)はマージせず閉じた。Langfuse 5ページ(Langfuse・トップページ・良いトレース・評価の基本概念・LLMオブザーバビリティ)を問いと答え型で書き直し。index の折りたたみ型は存続。
