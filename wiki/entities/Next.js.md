---
type: entity
created: 2026-07-15
updated: 2026-12-02
tags: [技術, Web開発, Next.js]
sources: ["raw/nextjsjp.org トップページ (2026-07-15取得).md", "raw/nextjsjp.org Next.js 16アップグレードガイド (2026-07-15取得).md"]
---

# Next.js

> **要するに何?** — Web サイトを作るための枠組みで、画面の表示からデータの取得・書き換えまでを1つでこなせる。開発元は Vercel 社。画面の部品の多くをサーバーで組み立てるのが基本の考え方である。2026-07 時点の最新版は version 16。

```mermaid
flowchart TB
  A["① 住所とページ移動"] --> B["② 画面の部品<br>(サーバー側・ブラウザ側)"]
  B --> C["③ データの取得と書き換え"]
  C --> D["④ 作り置き"]
  E["⑤ データだけ返す窓口"] -.-> C
  F["⑥ 部品を束ねる道具"] -.-> B
```

## どんな枠組みなの?

画面を部品で組み立てる土台(React)の上に作られた、表示からサーバー処理まで扱える Web の枠組み(フルスタックフレームワーク)である。

## 中心になる仕組みは何?

部品をサーバーで描画する設計 [[React Server Components]]、画面から直接呼べるサーバー側の更新処理 [[Server Actions]]、作り置きの新しい決め方 [[Cache Components]] の3つである。1つ目を土台に残り2つを組み合わせ、データ取得から画面更新までを完結させる。

## 住所とページ移動はどう作るの?(図①)

フォルダとファイルの置き場所がそのまま住所になる(`page` / `layout`、角括弧の `[slug]` でデータで変わる住所)。詳細は [[nextjsjp.org レイアウトとページ]]。移動は、リンクの部品(`<Link>`)による自動の先読み・出来た部分から順に送ること・ブラウザ内での画面の差し替えで速くする。詳細は [[nextjsjp.org リンクとナビゲーション]]。

## 画面の部品はどこで動くの?(図②)

既定はサーバーだけで動く部品(Server Component)で、印(`'use client'`)を付けた所からブラウザでも動く部品になる。詳細は [[React Server Components]]、[[nextjsjp.org ServerコンポーネントとClientコンポーネント]]。

## データの取得と書き換えはどうするの?(図③)

取得は Server Component の中で直接待って取る。ブラウザ側の部品へは「後で届く値」を渡し、受け取る関数(`use`)で取り出す([[nextjsjp.org データの取得]])。書き換えは印(`'use server'`)を付けた [[Server Actions]] で行う([[nextjsjp.org データの更新]])。

## 作り置き・窓口・組み立てはどうなっているの?(図④⑤⑥)

それぞれ専用の仕組みがある。
- 作り置き — version 16 の新しい決め方 [[Cache Components]] と、名札単位の作り直し([[nextjsjp.org キャッシングと再検証]])
- データだけを返す窓口 — Route Handlers(`route.ts`)([[nextjsjp.org Route Handlers]])
- 部品を束ねる道具 — [[Turbopack]](version 16 で既定)([[nextjsjp.org Turbopack]])

## version 16 で、速さと作り置きは何が変わったの?

2つある。
- **[[Turbopack]] が既定の道具に** — 従来の道具(webpack)を使うには `--webpack` を付ける
- **[[Cache Components]]** — 試験段階だった「外枠を先に作り置きし、変わる部分を後から流し込む方式(PPR)」の後継。「既定は毎回作る・作り置きは明示」への方針転換

## 要求の情報の読み方はどう変わったの?

待たずに読む書き方が削除された。利用者の要求の情報を読む関数(`cookies` / `headers` / `params` / `searchParams`)は、結果を待ってから使う形(非同期)に完全移行した。

## middleware はどうなったの?

名前が変わった。全ての要求の手前で動く処理(middleware)は `proxy.ts` になり、通常のサーバー環境(nodejs)だけで動く。

## React まわりでは何が増えたの?

React 19.2 と、自動で最適化する道具(React Compiler)に対応した。React の新しい機能(`ViewTransition`、`useEffectEvent` など)も使える。

## 型まわりでは何が増えたの?

ページ・外枠・窓口の引数の型を書く補助(`PageProps` / `LayoutProps` / `RouteContext`)が、全体で使えるようになった。型は `next typegen` で生成される。

## どうやって移行するの?

書き換えを自動で行う道具(コードモッド)を `npx @next/codemod@canary upgrade latest` で動かす。詳細は [[nextjsjp.org Next.js 16アップグレードガイド]]。

## どこで学べるの?

日本語なら [[nextjsjp.org]](非公式。公式と同期)、公式は https://nextjs.org である。

## 関連

[[React Server Components]] / [[Server Actions]] / [[Cache Components]] / [[Turbopack]] / [[nextjsjp.org]]
