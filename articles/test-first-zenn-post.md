---
title: "Zennへの初投稿テスト - GitHub連携で記事を公開してみる"
emoji: "🧪"
type: "tech"
topics: ["zenn", "github", "test"]
published: true
---

## この記事について

これはZennとGitHubリポジトリを連携して、記事が正しく公開されるかを確認するためのテスト投稿です。

## やったこと

GitHubリポジトリの `articles/` フォルダにマークダウンファイルを置いて、Zennに自動で記事が反映されるかを試しています。

## Zenn × GitHub連携の流れ

1. GitHubにリポジトリを作る
2. Zennの設定画面でリポジトリを連携する
3. `articles/` フォルダにマークダウンファイルを置く
4. mainブランチにpushすると自動で記事が公開される

## フロントマターについて

Zennの記事には先頭にフロントマター（YAML形式のメタデータ）が必要です。`published: true` にすると公開、`false` だと下書きになります。

## おわりに

テスト投稿が無事に表示されていれば成功です！
