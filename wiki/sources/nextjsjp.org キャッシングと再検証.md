---
type: source
created: 2026-07-15
updated: 2026-12-02
tags: [技術, Web開発, Next.js]
sources: ["raw/nextjsjp.org キャッシングと再検証 (2026-07-15取得).md"]
---

# nextjsjp.org キャッシングと再検証

> **要するに何?** — Web サイトの枠組み [[Next.js]] で、取ってきたデータを作り置きする方法と、古くなった作り置きを作り直させる方法の説明である。作り置きは自分で選んだ所だけに効き、作り直しは時間・名札・ページの単位で指示できる。

```mermaid
flowchart LR
  A["① データを取る"] -->|"指定したときだけ"| B["② 作り置き"]
  B --> C["③ 時間が来たら<br>作り直す"]
  B --> D["④ 名札で<br>作り直させる"]
  B --> E["⑤ ページ単位で<br>作り直させる"]
```

## 取ったデータは作り置きされるの?(図①②)

データ取得の関数(`fetch`)の結果は、既定では作り置き(キャッシュ)されない。`cache: 'force-cache'` を指定すると作り置きされる。

## 時間が来たら作り直すには?(図③)

`fetch` に `next: { revalidate: 秒数 }` を付ける。その秒数が過ぎた作り置きは作り直される。

## fetch 以外の取得も作り置きできるの?

できる。データベースへの問い合わせなど、結果を後で返す関数(非同期関数)は、`unstable_cache` で包めば作り置きされる。作り置きを区別するための鍵の並びと、名札(`tags`)・作り直す間隔(`revalidate`)を指定できる。

## 名札で作り直させるには?(図④)

名札を指定して作り直させる(再検証)関数 `revalidateTag` を使う。動きは2つある。
- `revalidateTag(tag, 'max')` — 古いものを返しつつ裏で作り直す(stale-while-revalidate)。推奨
- `revalidateTag(tag)` — すぐに期限切れにする従来の動き。非推奨

## 書き込んだ直後に、自分の変更を確実に見せるには?(図④)

新しい関数 `updateTag` を使う。画面から直接呼べるサーバー側の更新処理(Server Action)の中でだけ使え、作り置きをすぐに期限切れにする。自分が書いた内容をすぐ読めるようにする用途(read-your-own-writes)のためにある。

## ページ単位で作り直させるには?(図⑤)

`revalidatePath` を使う。データだけを返す窓口(Route Handler)か Server Action の中で呼ぶ。

## 関連

[[Cache Components]](version 16 の新しい作り置きの仕組み。こちらが今後の主流)/ [[Server Actions]](更新後の作り直しの起点)/ [[nextjsjp.org Cache Components]]

コード上の名前(索引): `fetch` + `force-cache`, `next.revalidate`, `next.tags`, `unstable_cache`, `revalidateTag('tag', 'max')`, `updateTag`, `revalidatePath`, `connection`
