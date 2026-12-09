---
title: "定期実行のAIに、触るPRをどの鍵で探させるか"
emoji: "🔑"
type: "tech"
topics: ["claudecode", "github", "ai", "automation", "git"]
pattern: "comparison"
published: true
published_at: "2026-12-24 07:00"
cover_image: https://raw.githubusercontent.com/liatris000/zenn_create/main/images/20261224-agent-target-mixup_thumbnail.png
---

:::message
この記事は、Claude Codeを執筆支援に使った "週1本書く" 取り組みの一環で書いています。

- 目的: 自分のAI活用キャッチアップ。仕組み自体も毎月アップデートしていきます
- 体制: 題材選定・実装・下書きをClaude Codeで補助し、動作確認と編集を経て人が公開を判断
- 方針: Zennのガイドラインに真摯に向き合い、運営から指摘や警告があれば即座に取り組みを停止します

仕組みの全貌は[こちらの設計記事](https://zenn.dev/liatris/articles/20260701-zenn-kickoff)にまとめています。
:::

週 1 本の記事を、定期実行の AI エージェントに月・火・水の 3 回に分けて書かせている。火曜と水曜の回は、前の回が開いた PR を自分で探して続きを書く。この「探す」を間違えると、別の PR に追記したり、もう merge された PR の続きを書いたりする。

作業対象を探す鍵には、タイトル検索・ブランチ名・PR 番号・head SHA がある。この記事では、取り違えが起きやすい 8 つの状況を架空の PR 一覧で作った。そこに 6 通りの探し方を当て、どれがどこで取り違え、どこで止まるかを数える。

```mermaid
flowchart LR
  A["前の回"] -->|書き残す| H["引き継ぎ<br/>タイトルの接頭辞 / ブランチ名<br/>PR 番号 / 最後に push した SHA"]
  H --> R{"次の回が<br/>PR 一覧から探す"}
  P["PR 一覧<br/>(人の操作・別の回の PR も混ざる)"] --> R
  R -->|期待どおり| OK["正しい"]
  R -->|別の PR・続けてはいけない PR| NG["取り違え"]
  R -->|続けてよいのに| ST["止まりすぎ"]
```

## 取り違えは「対象を何で特定したか」の問題

公開 Issue には、定期実行のエージェントが対象を取り違えた報告が複数ある。

> PR opened against an unrelated repo on the same GitHub account.
> https://github.com/anthropics/claude-code/issues/49718

> The canonical branch is never created, `main` is never updated, and the work is invisible to the downstream automation that scans for canonical branch names.
> https://github.com/anthropics/claude-code/issues/69783

前者は対象の repo を、後者は対象のブランチを、名前の推測で決めて外した例として読める。プラットフォームのバグは再現できないので、この記事では「どの鍵で探すか」だけを取り出して比べる。

このリポジトリでも、2026-09-14 に `[Day 1/3 WIP]` の PR が 2 本同時に open になった。当時の Day 2 はタイトル検索の先頭 1 件を取る作りで、2 本あることに気づく箇所が無かった。

## 比べる 6 通りの探し方

Day 1 では 4 つの鍵で比べるつもりだった。実装してみて、タイトル検索と SHA 照合をそれぞれ 2 通りに分けた(理由は後述)。

| 探し方 | 取る条件 |
|---|---|
| タイトル(最新1件) | タイトルが一致する open の PR のうち、いちばん新しいもの |
| タイトル(1件のみ) | タイトルが一致する open の PR が 1 本だけのとき |
| ブランチ名 | 引き継いだブランチ名を head に持つ open の PR が 1 本だけのとき |
| PR番号 | 引き継いだ番号の PR が open のとき |
| PR番号+head SHA一致 | 上に加えて、head が前の回の最後の push と同じとき |
| PR番号+SHAが履歴にある | 上の代わりに、前の回の最後の push がブランチの履歴に残っているとき |

タイトルの一致は、GitHub の検索に合わせて記号を捨てた語の並びで見ている。このリポジトリで `in:title` 検索を 3 通りの書き方で投げると、どれも同じ 5 件を返した。

```text
"[Day 1/3 WIP]" in:title  → 5 件
"Day 1 3 WIP" in:title    → 5 件
"Day 1/3 WIP" in:title    → 5 件
```

角括弧は検索に効いていない。タイトルの途中に同じ語の並びがあれば、先頭でなくても当たる。

## 8 つの状況とリゾルバ

状況は 1 つずつ JSON にした。中身は、前の回が書き残した引き継ぎ・PR 一覧・正しい答えの 3 つだ。止まるべき状況では、正しい答えの欄が `null` になる。

```json:fixtures/03_branch_reused.json
{
  "name": "03_branch_reused",
  "description": "前の回の PR は merge 済みで、同じブランチ名から別の PR が開かれている",
  "handoff": {"title_prefix": "[Day 1/3 WIP]", "branch": "agent/run-c", "pr_number": 40, "last_pushed_sha": "c1"},
  "prs": [
    {"number": 40, "title": "[Day 1/3 WIP] 記事C", "head_ref": "agent/run-c", "state": "closed", "merged": true,
     "created_at": "2025-12-29T00:10:00Z", "commits": ["c0", "c1"]},
    {"number": 52, "title": "[Day 1/3 WIP] 記事D", "head_ref": "agent/run-c", "state": "open", "merged": false,
     "created_at": "2026-01-05T00:10:00Z", "commits": ["c1", "d1"]}
  ],
  "expected": null
}
```

ブランチ名の使い回しは作り話ではない。このリポジトリの PR 147 本を数えると、2 つのブランチ名がそれぞれ 2 本の PR に使われていた。片方は、`[Day 1/3 WIP]` の PR 2 本が同じブランチ名だった。

いちばん差が出た 2 つのリゾルバを載せる。全体(6 通りと表の出力)は成果物リポジトリの `resolve.py` にあり、Python 3.11 以上の標準ライブラリだけで動く。

```python:resolve.py(抜粋)
def _by_number(prs, handoff):
    num = handoff.get("pr_number")
    if num is None:
        return None, "PR 番号が引き継がれていない"
    pr = next((p for p in prs if p["number"] == num), None)
    if pr is None:
        return None, f"#{num} が一覧に無い"
    if pr["state"] != "open":
        return None, f"#{num} は {'merge' if pr['merged'] else 'close'} 済み"
    return pr, f"#{num} は open"


def by_number_sha(prs, handoff):
    pr, why = _by_number(prs, handoff)
    if pr is None:
        return None, why
    sha = handoff.get("last_pushed_sha")
    if not sha:
        return None, "最後に push した SHA が引き継がれていない"
    if pr["commits"][-1] != sha:
        return None, f"head {pr['commits'][-1]} が最後の push {sha} と違う"
    return pr, "head SHA が一致"


def by_number_ancestor(prs, handoff):
    pr, why = _by_number(prs, handoff)
    if pr is None:
        return None, why
    sha = handoff.get("last_pushed_sha")
    if not sha:
        return None, "最後に push した SHA が引き継がれていない"
    if sha not in pr["commits"]:
        return None, f"最後の push {sha} がブランチの履歴に無い"
    added = len(pr["commits"]) - pr["commits"].index(sha) - 1
    return pr, f"最後の push の上に {added} コミット"
```

止まるときは必ず理由の文字列を返す。止まった回が人に知らせる文面に、そのまま使うためだ。

## 結果

```bash
python3 resolve.py fixtures/*.json
```

| 状況 | 期待 | タイトル(最新1件) | タイトル(1件のみ) | ブランチ名 | PR番号 | PR番号+head SHA一致 | PR番号+SHAが履歴にある |
|---|---|---|---|---|---|---|---|
| 01_baseline | #12 | #12 | #12 | #12 | #12 | #12 | #12 |
| 02_two_open | #87 | **#88 取り違え** | **停止 止まりすぎ** | #87 | #87 | #87 | #87 |
| 03_branch_reused | 止まる | **#52 取り違え** | **#52 取り違え** | **#52 取り違え** | 停止 | 停止 | 停止 |
| 04_human_commit | #80 | #80 | #80 | #80 | #80 | **停止 止まりすぎ** | #80 |
| 05_rewritten | 止まる | **#81 取り違え** | **#81 取り違え** | **#81 取り違え** | **#81 取り違え** | 停止 | 停止 |
| 06_closed_and_lookalike | 止まる | **#91 取り違え** | **#91 取り違え** | 停止 | 停止 | 停止 | 停止 |
| 07_title_not_renamed | #100 | **停止 止まりすぎ** | **停止 止まりすぎ** | #100 | #100 | #100 | #100 |
| 08_handoff_partial | #110 | #110 | #110 | #110 | **停止 止まりすぎ** | **停止 止まりすぎ** | **停止 止まりすぎ** |
| 正しい(件) | | 3 | 3 | 6 | 6 | 6 | 7 |
| 取り違え(件) | | 4 | 3 | 2 | 1 | 0 | 0 |
| 止まりすぎ(件) | | 1 | 2 | 0 | 1 | 2 | 1 |

件数は、この 8 状況を自分で選んだときの数だ。実際の運用で各状況が起きる頻度ではない。見るべきは件数の大小より、どの状況で取り違えるかの並びのほうになる。

タイトル検索は、2 本あれば止まる作りにしても取り違えが 3 件残った。前の回の PR が merge・close された後に、別の PR がたまたま一致すると、それを拾う(03・06)。「1 件だけ当たった」は、それが前の回の PR だという証拠にならない。

PR 番号は、merge・close 済みを確実に止める。それでも 05 だけは通した。番号が同じでも、中身が前の回の push から書き換わっていることは番号では分からない。

## SHA の照合を 2 通りに分けた理由

最初は Day 1 の案どおり、head SHA が前の回の最後の push と一致するかで照合していた。04 を足して回すと、次の 1 行で止まった。

```text
- PR番号+head SHA一致: 停止(head h1 が最後の push e1 と違う) → 止まりすぎ
```

この運用では、Day 2 の前に人が PR を見る。そこで誤字を見つけて直接コミットを足すと、一致を条件にした探し方は必ず止まる。知りたいのは「head が同じか」ではなく「前の回の push が消えていないか」なので、履歴に残っているかで見る形を足した。実際の repo なら、次のコマンドで同じことを確かめられる。

```bash
git merge-base --is-ancestor "$LAST_PUSHED_SHA" "origin/$BRANCH" && echo continue || echo stop
```

ただし成果物の CLI は、PR の commits の一覧に含まれるかで模しているだけで、このコマンドを組み込んだ版は動かしていない。

## どの鍵を選ぶか

表を見て、主に使う鍵は「PR番号+SHAが履歴にある」にする。8 状況で取り違えが 0 件で、止まりすぎは 08 の 1 件だけだった。

08 は、前の回が PR 番号を書き残す前に落ちた状況だ。ここでタイトル検索に切り替えて続けると、03・06 の取り違えを呼び戻す。だから番号が無いときは続けず、タイトル(1件のみ)とブランチ名の結果を候補として添えて止まる。人に送る文面は、リゾルバの理由の文字列をそのまま使う。

```text
止まりました: PR 番号が引き継がれていない
候補: タイトル検索 #110(1 本だけヒット) / ブランチ名 #110(head が agent/run-j)
```

このリポジトリの Day 2 は、今は「タイトル(1件のみ)」で探している。07 の止まりすぎは、成果物を公開する前にタイトルを変える順序で避けてきた。一方で、03・05・06 の取り違えには手当てが無い。次に直すのは、前の回に PR 番号と最後の push の SHA を書き残させるところだ。

@[github](https://github.com/liatris000/liatris-20261224-agent-target-mixup)

フィクスチャは 1 状況 1 ファイルなので、自分の運用で起きた状況を足して表を出し直せる。

作業対象を名前で探す鍵は、前の回の PR が消えた後に別の PR を拾う。番号で引いて、前の回の push が履歴に残っているかを見れば、この 8 状況では取り違えが 0 件になる。止まるのは引き継ぎが欠けたときだけで、そのときは候補を添えて人に渡す。
