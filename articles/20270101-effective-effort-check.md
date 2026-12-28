---
title: "Claude Codeのeffort、設定と実際の値を照合する"
emoji: "🎚️"
type: "tech"
topics: ["claudecode", "claude", "ai", "python"]
pattern: "comparison"
published: false
published_at: "2027-01-01 07:00"
---

:::message
この記事は、Claude Codeを執筆支援に使った "週1本書く" 取り組みの一環で書いています。

- 目的: 自分のAI活用キャッチアップ。仕組み自体も毎月アップデートしていきます
- 体制: 題材選定・実装・下書きをClaude Codeで補助し、動作確認と編集を経て人が公開を判断
- 方針: Zennのガイドラインに真摯に向き合い、運営から指摘や警告があれば即座に取り組みを停止します

仕組みの全貌は[こちらの設計記事](https://zenn.dev/liatris/articles/20260701-zenn-kickoff)にまとめています。
:::

<!-- Day 1: 構成案。本文・コード・表は Day 2 で書く -->

<!-- リード(1〜2 段落)
Claude Code 2.1.354 で既定が Opus 5.6 / Sonnet 5.6 になり、effort は medium から始まる。5.5 で保存した段は引き継がれない。
effort を決める場所は複数あり、効かない置き方をしてもエラーは出ない。
「設定ファイルに書いた値」ではなく「リクエストが実際に走った値」をログで確かめる。 -->

<!-- 全体像の図(mermaid): 設定する場所(環境変数 / --effort / --settings / プロジェクト設定 / ユーザー設定 / modelSettings / skill・subagent の frontmatter)
→ claude -p で 1 回ずつ実行 → セッションの jsonl の "effort" → 設定値と実効値の照合表 -->

## 実際に使われた effort はログに残っている

<!-- ~/.claude/projects/**/<session-id>.jsonl の assistant 行にある effort。
--output-format json の session_id からログを引く手順を、中身を伏せた行の例で示す -->

## 設定する場所ごとに 1 回ずつ走らせて照合する

<!-- 使い捨ての CLAUDE_CONFIG_DIR とプロジェクトを作り、置き場所ごとに claude -p を走らせるスクリプト。
結果は「設定した場所 / 書いた値 / 実際の値」の表にする。モデル(Opus 5.6 / Sonnet 5.6)でも分ける。
表の値は実行結果だけを載せる -->

## 書いたのに効かなかった置き方

<!-- ユーザー設定の最上位の effortLevel が新しいモデルで無視される点を、公式ドキュメントの原文と実行結果で並べる。
5.5 向けの modelSettings が 5.6 に届くか、skill / subagent の frontmatter と環境変数のどちらが勝つかも確かめる。
公式の記述と食い違った行があれば、そのまま書く -->

## どこに書くと決めたか

<!-- 対話・定期実行(-p)・subagent で、それぞれどこに書くかを表の結果から決める。
どの段が良いか(medium と high の品質比較)は既に実測記事があるので扱わず、リンクで紹介する -->

<!-- 締め: effort は設定ファイルではなく、走った後のログで確かめる、を言い切る -->
