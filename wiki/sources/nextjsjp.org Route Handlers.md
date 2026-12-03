---
type: source
created: 2026-07-15
updated: 2026-12-02
tags: [技術, Web開発, Next.js]
sources: ["raw/nextjsjp.org Route Handlers (2026-07-15取得).md"]
---

# nextjsjp.org Route Handlers

> **要するに何?** — Web サイトを作る枠組み [[Next.js]] で、画面ではなくデータだけを返す窓口を作る方法の説明である。決まった名前のファイルを置き、要求の種類ごとに処理を書く。

```mermaid
flowchart LR
  A["① 外部からの要求<br>(取得・作成・削除など)"] --> B["② 窓口のファイル"]
  B --> C["③ 種類ごとの処理"]
  C --> D["④ 応答を返す"]
  B -.->|"対応しない種類"| E["⑤ 受け付けないと返す"]
```

## 何を作る仕組み?(図②)

データだけを返す窓口(API エンドポイント)を作る仕組みである。`app` フォルダ内に `route.js` / `route.ts` を置き、Web 標準の要求・応答の型(Request / Response)で処理を書く。古い作り方(`pages` フォルダ)で同じ役割をした仕組み(API Routes)に当たる。

## どんな要求を受けられるの?(図①③⑤)

要求の種類(HTTP メソッド)のうち `GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS` に対応する。書いていない種類が来ると、「その種類は受け付けない」という番号(405)を返す。

## 応答は作り置きされるの?

既定ではされない。`export const dynamic = 'force-static'` と書けば、`GET` に限って作り置きを選べる。

## 置き方の注意は?

同じ URL の階層(ルートセグメント)に、画面のファイル `page.js` と `route.js` は同居できない。どちらのファイルも、その場所への全ての種類の要求を受け持つからである。

## 型はどう付けるの?

型の検査を足した JavaScript(TypeScript)では、全体で使える型の補助(`RouteContext<'/users/[id]'>`)で引数 `context` に型を付けられる。型は `next dev` / `build` / `typegen` で生成される。

## 関連

[[Next.js]] / [[nextjsjp.org Next.js 16アップグレードガイド]]

コード上の名前(索引): `route.ts`, `NextRequest`, `NextResponse`, `dynamic = 'force-static'`, `RouteContext`, `next typegen`
