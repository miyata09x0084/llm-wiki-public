---
type: source
created: 2026-07-15
updated: 2026-12-02
tags: [技術, Web開発, Next.js]
sources: ["raw/nextjsjp.org Next.js 16アップグレードガイド (2026-07-15取得).md"]
---

# nextjsjp.org Next.js 16アップグレードガイド

> **要するに何?** — Web サイトを作る枠組み [[Next.js]] を version 15 から 16 へ上げるときの手順書である。何が動かなくなり、何が新しく使えるかの一次情報として、このサイトの取り込みの中で最も重要なソースである。

```mermaid
flowchart LR
  A["① 道具で<br>自動的に上げる"] --> B["② 動かす前提を<br>確かめる"]
  B --> C["③ 動かなくなる<br>書き方を直す"]
  C --> D["④ 作り置きの<br>新しい命令に移る"]
  D --> E["⑤ 消えた機能を<br>使っていないか確かめる"]
```

## どうやって上げるの?(図①)

書き換えを自動で行う道具(コードモッド)を `npx @next/codemod@canary upgrade latest` で動かすのが基本である。もう1つの手段として、AI に作業を任せる仕組み(AI エージェント)へ Next.js の情報をつなぐ道具(Next.js DevTools MCP、`next-devtools-mcp`)で自動化もできる。

## 動かすのに何が必要?(図②)

Node.js 20.9 以上と TypeScript 5.1 以上である。前者は JavaScript をサーバーで動かす実行環境(Node.js)、後者は型の検査を足した JavaScript(TypeScript)である。

## 部品を束ねる道具はどう変わるの?(図②)

開発中も公開用の組み立て時も、[[Turbopack]] が既定の道具になる。従来の道具(webpack)向けの独自設定が残っていると組み立てが失敗し、`--webpack` を付けると従来の道具で回避できる。

## 要求の情報の読み方はどう変わるの?(図③)

利用者の要求の情報を読む関数(`cookies` / `headers` / `draftMode` / `params` / `searchParams`)は、結果を待ってから使う形(非同期)でしか使えなくなる。待たずにそのまま読む書き方は完全に削除された。

## middleware はどうなるの?(図③)

全ての要求の手前で動く処理(middleware)は、名前が `proxy` に変わる。動かせる環境は通常のサーバー(nodejs)だけになり、利用者の近くの拠点(edge)には対応しない。

## 他に動かなくなる変更は?(図③)

1つの画面に複数のページを並べて出す仕組み(並列ルート)では、全ての枠(スロット)に既定の中身を書いたファイル(`default.js`)が必須になった。

## 作り直しの命令はどう変わるの?(図④)

作り置きの作り直しの命令が整理された。
- `revalidateTag(tag, 'max')` — 新しい書き方(引数の追加)
- `updateTag` — 新しく追加
- `refresh` — 新しく追加。サーバー側の更新処理の中から画面を更新する

## 作り置きの機能はどうまとまったの?(図④)

[[Cache Components]] に一本化された。動かない外枠を先に作り置きし、変わる部分を後から流し込む方式(PPR)の試験用スイッチ(`experimental_ppr`・`dynamicIO`)は削除され、`cacheComponents: true` の1つに統一された。作り置き期間と名札の指定(`cacheLife` / `cacheTag`)は正式版になった。

## 何が削除されたの?(図⑤)

次の3つである。
- 携帯向けの軽量ページの仕組み(AMP)— 完全削除
- コードの書き方を検査するコマンド(`next lint`)— 削除
- 実行時の設定値の受け渡し(`serverRuntimeConfig` / `publicRuntimeConfig`)— 削除

## 画像まわりは何が変わるの?(図⑤)

画像を表示する部品(`next/image`)の既定値が変わり、古い指定は非推奨になった。
- 非推奨: 旧版の部品と、画像の取得先の許可指定(`next/legacy/image`・`images.domains`)
- 既定値の変更: 画像の作り置き期間(`minimumCacheTTL`)が4時間、画質の候補(`qualities`)が `[75]`、画像サイズの候補(`imageSizes`)から 16px を削除

## この取り込みに欠けはあるの?

本文は全文そろっているが、表記に少し乱れがある。ページ取得の道具(WebFetch)では要約しか得られなかったため、ページを直接ダウンロードし(curl)、文書の形式へ変換した(HTML→Markdown)。全24セクション・約1100行。コードブロックの一部に原文サイト由来の全角カンマと、タブ切替の画面部品のラベルが残っている。

## 関連

[[Next.js]] / [[Turbopack]] / [[Cache Components]] / [[nextjsjp.org トップページ]]

コード上の名前(索引): `proxy.ts`, `cacheComponents`, `updateTag`, `refresh`, `revalidateTag(tag, 'max')`, `--webpack`, `PageProps` / `LayoutProps` / `RouteContext`, `next typegen`, `reactCompiler`, React 19.2(`ViewTransition` / `useEffectEvent` / `Activity`)
