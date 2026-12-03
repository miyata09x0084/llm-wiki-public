---
type: source
created: 2026-07-15
updated: 2026-12-02
tags: [技術, Web開発, Next.js]
sources: ["raw/nextjsjp.org Cache Components (2026-07-15取得).md"]
---

# nextjsjp.org Cache Components

> **要するに何?** — Web サイトを作る枠組み [[Next.js]] の version 16 で入った、「どこを作り置きするか」の新しい決め方の入門ページである。何もしなければ毎回作り直し、作り置きしたい所だけ自分で印を付ける、という方針に切り替わった。

```mermaid
flowchart LR
  A["① 機能をオンにする"] --> B["② 全ページが<br>毎回作り直しに"]
  B --> C["③ 遅い部分は<br>後から流し込む"]
  B --> D["④ 作り置きしたい所に<br>印を付ける"]
  D --> E["⑤ 古くなったら<br>作り直させる"]
```

## 何が変わるの?(図①②)

設定で機能をオンにする(`cacheComponents: true`)と、全ページが既定で「アクセスのたびに作る」扱いになる。従来の既定は「事前に作っておく」だったので、逆向きへの転換である。オンにするかどうかは自分で選ぶ。

## この機能の中身は何?

[[Cache Components]] と呼ばれ、2つの仕組みをまとめて実装したものである。
- 動かない外枠を先に作り置きし、変わる部分を後から流し込む方式(Partial Prerendering、PPR)
- 作り置きしたい所に付ける印(`use cache`)

## 遅い部分や作り置きしたい部分はどう扱うの?(図③④)

道具は3つである。
- 利用者ごとに変わる要求の情報(`cookies` / `headers` / `searchParams`)を使う部分は、読み込み中の仮表示を出す枠(`<Suspense>`)で囲む
- 外部やデータベースから取るデータ(`fetch` / DB)を使う部分も同じ枠で囲み、出来た部分から順に送る
- 作り置きしたい部分には `use cache` を書く

## 作り置きが古くなったらどうするの?(図⑤)

作り置きに名札を付け(`cacheTag`)、名札を指定して作り直させる(再検証)。作り置き全体ではなく、関係する所だけを狙って作り直せる。

## 作り直し方は選べるの?

2通りから選べる。
- `updateTag` — 即座に作り直す
- `revalidateTag` — 古いものを返しつつ裏で作り直す(stale-while-revalidate)

## 従来の設定はどうなるの?

ページ単位の設定(`dynamic` / `revalidate` / `fetchCache` など)は不要になり、`use cache` と作り置き期間の指定(`cacheLife`)へ移る。サーバーの代わりに利用者の近くの拠点で動かす実行環境(Edge Runtime)には対応しない。

## 関連

[[Cache Components]](概念ページ)/ [[Next.js]] / [[nextjsjp.org キャッシングと再検証]]

コード上の名前(索引): `use cache`, `cacheComponents`, `cacheLife`, `cacheTag`, `updateTag`, `revalidateTag`, `<Suspense>`, `connection`
