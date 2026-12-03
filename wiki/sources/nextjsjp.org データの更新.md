---
type: source
created: 2026-07-15
updated: 2026-12-02
tags: [技術, Web開発, Next.js]
sources: ["raw/nextjsjp.org データの更新 (2026-07-15取得).md"]
---

# nextjsjp.org データの更新

> **要するに何?** — Web サイトの枠組み [[Next.js]] で、フォームの送信などからデータを書き換える方法の説明である。サーバーで動く関数を画面から直接呼び、書き換えた後に作り置きを作り直させ、必要なら別ページへ移す。

```mermaid
flowchart LR
  A["① 画面の操作<br>(フォーム送信・クリック)"] --> B["② サーバーで動く<br>更新の関数"]
  B --> C["③ 作り置きを<br>作り直させる"]
  C --> D["④ 必要なら<br>別ページへ移す"]
  D --> E["⑤ 画面に反映"]
```

## 何を使って更新するの?(図②)

画面から直接呼べる、サーバー上で動く関数を使う。総称は Server Function で、データを書き換える用途のものを Server Action と呼ぶ([[Server Actions]])。呼び出しは常に、データを送る種類の要求(`POST`)だけで行われる。

## どう定義するの?

関数かファイルの先頭に印(`'use server'`)を書く。サーバーだけで動く部品(Server Component)の中なら、その場で定義できる。ブラウザでも動く部品(Client Component)の中では定義できず、別ファイルから読み込むだけである。

## どうやって呼ぶの?(図①)

2系統ある。
- フォームから — フォームやボタンの送信先の指定(`<form action>` / `formAction`)に関数を渡す
- 操作への反応から — クリック時の処理(`onClick` など)や、表示後に動く処理(`useEffect`)の中で呼ぶ

## 更新した後、作り置きはどうするの?(図③)

古くなった作り置きを作り直させる(再検証)。ページ単位なら `revalidatePath`、名札単位なら `revalidateTag` を呼ぶ。

## 別ページへ移すには?(図④)

`redirect` を呼ぶ。`redirect` は内部で処理の流れを打ち切る合図(制御フロー例外)を投げるため、その後のコードは実行されない。

## ブラウザに保存した値を変えると、画面はどうなるの?(図⑤)

画面にすぐ反映される。Server Action の中で、ブラウザがサイトごとに保存して毎回送る小さなデータ(Cookie)を書き込む・消すと、今のページと、複数ページで共有する外枠(レイアウト)が描き直されるからである。

## 関連

[[Server Actions]](概念ページ)/ [[nextjsjp.org キャッシングと再検証]] / [[nextjsjp.org ServerコンポーネントとClientコンポーネント]]

コード上の名前(索引): `'use server'`, `useActionState`, `startTransition`, `revalidatePath`, `revalidateTag`, `redirect`, `cookies`, `FormData`
