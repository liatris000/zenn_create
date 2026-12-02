---
title: "定期実行のAIが記事を出さなかった週を数え直す"
emoji: "📭"
type: "tech"
topics: ["claude", "claudecode", "ai", "automation", "github"]
pattern: "other"
published: true
published_at: "2026-12-17 07:00"
cover_image: https://raw.githubusercontent.com/liatris000/zenn_create/main/images/20261217-routine-miss-week-count_thumbnail.png
---

:::message
この記事は、Claude Codeを執筆支援に使った "週1本書く" 取り組みの一環で書いています。

- 目的: 自分のAI活用キャッチアップ。仕組み自体も毎月アップデートしていきます
- 体制: 題材選定・実装・下書きをClaude Codeで補助し、動作確認と編集を経て人が公開を判断
- 方針: Zennのガイドラインに真摯に向き合い、運営から指摘や警告があれば即座に取り組みを停止します

仕組みの全貌は[こちらの設計記事](https://zenn.dev/liatris/articles/20260701-zenn-kickoff)にまとめています。
:::

週 1 本の記事を、定期実行の AI エージェントに月・火・水の 3 日に分けて書かせている。PR 一覧を週ごとに並べ直すと、記事にならなかった週が 30 週中 8 週あった。

この記事では、実行ログではなく「その週に出るはずだった PR があるか」だけで週を数え直す。数え方のスクリプトと、このリポジトリで数えた結果、そこから決めた確認の置き場所を書く。

```mermaid
flowchart LR
  A["PR 一覧の JSON<br/>(タイトル・作成/merge/close 日時)"] --> B["週ごとにまとめる<br/>(月曜はじまり・JST)"]
  B --> C{"その週の PR"}
  C -->|merge 済み| D["記事"]
  C -->|merge されずに close| E["DayN で停止"]
  C -->|1 本も無い| F["PR なし"]
  E --> G["空振り週の数<br/>最長の連続<br/>close までの日数"]
  F --> G
```

## 空振りは「失敗」として見えない

同じ困りごとは英語圏でも繰り返し報告されている。定期実行のエージェントが止まっていたことに、6 日後まで誰も気づかなかったという例がある。

> It was broken for six days before anyone noticed.
> https://dev.to/idapixl/the-alarm-clock-was-broken-what-happens-when-your-ai-agents-cron-system-dies-48pl

> My AI agent's roundtable-standup cron job failed for 3 days without alerts.
> https://dev.to/anicca_301094325e/how-to-detect-cron-failures-in-ai-agent-systems-before-they-break-your-automation-2dai

このリポジトリでも事情は同じで、ルーティンは「対象の PR が無いので何もせず終了」も正常終了として扱う。実行ステータスを見ても、空振りの週は成功した週と区別がつかない。

## 週ごとに「出るはずだったもの」を決める

週を単位にして、期待する成果物を「その週の月曜に作られた記事の PR が merge されること」と決めた。記事の PR は、タイトル先頭の `[Day 1/3 WIP]` のような印で見分ける。数字の部分が、その PR がどの段階まで進んだかを表す。

判定に使うのは PR のタイトル・作成日時・merge 日時・close 日時だけで、本文は読まない。週は以下の 3 つに分ける。

| 分類 | 条件 |
|---|---|
| 記事 | その週の記事 PR が 1 本でも merge された |
| DayN で停止 | 記事 PR はあるが、どれも merge されずに close された。N は到達した段階 |
| PR なし | その週に記事 PR が 1 本も作られていない |

最初は「ルーティンが自動で close した週」と「人が close した週」も分けるつもりだった。ところが、merge されずに close された記事 PR 7 本の `closed_by` を API で引くと、全部が同じアカウントだった。ルーティンも同じアカウントのトークンで動いているので、PR の情報からは誰が閉じたかを区別できない。そこで分類の軸を、閉じた人ではなく到達した段階に替えた。

## PR 一覧から週を分類するスクリプト

入力は GitHub の REST API で取った PR 一覧の JSON。1 ページ 100 件までなので、ページ番号を明示して全部取る。このリポジトリは PR が 143 件で、2 ページに収まった。

```bash
for p in 1 2; do
  gh api "repos/OWNER/REPO/pulls?state=all&per_page=100&page=$p" > prs_$p.json
done
python3 count_weeks.py 2026-05-04 2026-11-30 prs_*.json
```

Python 3.11 の標準ライブラリだけで動く。週の区切りは JST の月曜にしている。

```python:count_weeks.py
import json
import re
import sys
from datetime import date, datetime, timedelta, timezone
from pathlib import Path

JST = timezone(timedelta(hours=9))
STAGE = re.compile(r"^\[Day ([123])/3")


def ts(v):
    return datetime.fromisoformat(v.replace("Z", "+00:00")) if v else None


def monday(dt):
    d = dt.astimezone(JST).date()
    return d - timedelta(days=d.weekday())


since, until, files = date.fromisoformat(sys.argv[1]), date.fromisoformat(sys.argv[2]), sys.argv[3:]
prs = {}
for path in files:
    for r in json.loads(Path(path).read_text(encoding="utf-8")):
        m = STAGE.match(r["title"])
        if m:
            prs[r["number"]] = (int(m.group(1)), ts(r["created_at"]), ts(r["merged_at"]), ts(r["closed_at"]))

weeks = {}
for num, (stage, created, merged, closed) in prs.items():
    weeks.setdefault(monday(created), []).append((num, stage, created, merged, closed))

week, misses, gaps, run, longest = since, [], [], 0, 0
while week <= until:
    cands = weeks.get(week, [])
    if any(c[3] for c in cands):
        status, run = "記事", 0
    else:
        if not cands:
            status = "PRなし"
        else:
            num, stage, created, _, closed = max(cands, key=lambda c: c[1])
            if closed is None:  # まだ open の週は数えない
                print(week, f"進行中 #{num}")
                week += timedelta(days=7)
                continue
            status = f"Day{stage}で停止 #{num}"
            gaps.append((closed - created).total_seconds() / 86400)
        misses.append(week)
        run += 1
        longest = max(longest, run)
    print(week, status)
    week += timedelta(days=7)

gaps.sort()
print(f"空振り {len(misses)} 週 / 最長連続 {longest} 週")
print("止まった PR が close されるまでの日数:", [round(g, 1) for g in gaps])
```

## 数えた結果

3 日サイクルの運用を始めた 2026-05-04 の週から、2026-11-23 の週までの 30 週を数えた。

| 分類 | 週数 |
|---|---|
| 記事 | 22 |
| Day1 で停止 | 1 |
| Day2 で停止 | 3 |
| PR なし | 4 |

空振りは 8 週で、最長は 2026-07-20 の週から 4 週続いた。その 4 週は「Day1 で停止 → PR なし → Day2 で停止 → PR なし」と交互に並んでいる。8/3 の週の PR は Day 2 で止まったまま、翌週の月曜をまたいで open だった。その翌週は PR が 1 本も作られていない。

止まった PR が close されるまでの日数は 1.6 / 6.4 / 7.9 / 31.6 日で、中央値は 7.2 日だった。中央値で見ると、次の週の Day 1 の頃まで誰も手を付けていなかったことになる。

いちばん重く見たのは、空振り 8 週のうち半分の 4 週が「PR なし」だったことだ。PR が無い週は、一覧に痕跡が何も残らない。だから「いつ気づいたか」を測ることもできない。止まった PR を探す方式では、空振りの半分を最初から見逃す。

## 気づくまでの日数を縮める確認

この数字から、確認は「失敗した PR を探す」のではなく「今週の PR が期待する段階まで進んでいるか」を見る形にすると決めた。PR なしの週は月曜に起きるので、確認も月曜から回す。

成果物リポジトリの `check` は、月曜に Day 1、火曜に Day 2、水曜以降に Day 3 を期待し、届いていなければ終了コード 1 を返す。過去の PR なしの 4 週の月曜を指定して回すと、4 週とも `NG` になった。

```text
$ python3 miss_weeks.py check data/sample_prs.json --now 2026-10-26T03:00:00Z
NG: 2026-10-26 の週の PR が無い(期待 Day1)
```

実行する時刻には注意が要る。この記事を書いている火曜の 09:11 JST に、今の PR 一覧で `check` を回すと NG が出た。

```text
NG: 2026-11-30 の週は Day1 で止まっている(期待 Day2)
```

ちょうど Day 2 のルーティンが動いている最中で、PR のタイトルがまだ Day 1 のままだったためだ。ルーティンは 09 時台に動くので、確認は月〜水の 12:00 JST に置く。

@[github](https://github.com/liatris000/liatris-20261217-routine-miss-week-count)

成果物リポジトリの README に、GitHub Actions の schedule で毎日回す例を載せた(この例自体はまだ動かしていない)。PR 一覧は今のタイトルと状態しか持たないので、過去の時刻を渡しても当時の判定は再現できない点も書いてある。

## 締め

この 30 週では、空振り 8 週の半分が PR 一覧に何も残さず、止まった PR も中央値 7.2 日放置されていた。実行が成功したかではなく、出るはずの成果物が曜日ごとの段階まで来ているかを毎日見れば、PR が無い週もその日のうちに見つけられる。
