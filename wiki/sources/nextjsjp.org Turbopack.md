---
type: source
created: 2026-07-15
updated: 2026-12-02
tags: [技術, Web開発, Next.js]
sources: ["raw/nextjsjp.org Turbopack (2026-07-15取得).md"]
---

# nextjsjp.org Turbopack

> **要するに何?** — 大量のプログラム部品を束ねてブラウザ用にまとめる道具 [[Turbopack]] の説明書である。Web サイトの枠組み [[Next.js]] の version 16 から標準の道具になった。速さの理由と、従来の道具との違いが書いてある。

```mermaid
flowchart LR
  A["① 書いたプログラム"] --> T["② Turbopack<br>(標準の道具)"]
  T --> B["③ ブラウザ用・サーバー用の<br>まとまり"]
  A -.->|"指定すれば"| W["④ 従来の道具<br>(webpack)"]
  W -.-> B
```

## どんな道具なの?(図②)

プログラム部品を束ねる道具(バンドラー)のうち、変わった所だけをやり直すもの(インクリメンタル)である。Rust という高速な言語で作られている。v16.0.0 で [[Next.js]] の既定のバンドラーになり、設定は要らない。

## 従来の道具には戻せるの?(図④)

戻せる。従来の道具(webpack)を使うには、コマンドに `--webpack` を付ける。

## なぜ速いの?

作業を減らす工夫が4つある。
- 統一グラフ — ブラウザ用とサーバー用の部品の関係を1つの図で管理する
- 開発時バンドル — 開発中も束ねて扱う
- 結果の作り置き — 一度やった計算は関数単位まで覚えておき、繰り返さない
- 遅延バンドル(レイジーバンドリング)— 実際に要求されたものだけを束ねる

## 見た目の指定はどう処理されるの?

画面の見た目の指定(CSS)は、Lightning CSS という道具で処理する。CSS を書きやすくした言語(Sass)にも対応する。

## 変換道具の設定はそのまま使えるの?

使える。プログラムの変換道具(Babel)の設定ファイルがあれば、v16 以降は自動で Babel を使う。

## 見た目の指定まわりで webpack と何が違うの?

差は3つある。
- 部品ごとの CSS(CSS モジュール)の適用順が異なる場合がある。Turbopack は読み込み順に厳密に従うためである
- Sass で `~`(チルダ)から始まる読み込みに未対応
- Sass の自作関数の指定(`sassOptions.functions`)に未対応

## 最適化や拡張では何が足りないの?

2つ足りない。
- 使わない部分を細かく削る最適化(Inner Graph Optimization)が未実装で、まとまりが大きくなりうる
- webpack の拡張機能(プラグイン)に未対応。ファイルの変換処理(ローダー)には対応する

## 試験中の機能はあるの?

結果をディスクに保存して次回に再利用する機能(ファイルシステムキャッシュ)がベータ版である。開発時は `experimental.turbopackFileSystemCacheForDev`、組み立て時は `...ForBuild` で有効にする。

## 関連

[[Turbopack]](エンティティページ)/ [[Next.js]] / [[nextjsjp.org Next.js 16アップグレードガイド]]

コード上の名前(索引): `--webpack`, `turbopack.rules`, `turbopack.resolveAlias`, `turbopack.resolveExtensions`, `NEXT_TURBOPACK_TRACING=1`, `experimental.turbopackFileSystemCacheForDev`
