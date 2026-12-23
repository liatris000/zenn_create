---
title: "自動コンパクト400K化の影響を、自分のログで数える"
emoji: "🗜️"
type: "tech"
topics: ["claudecode", "claude", "ai", "python"]
pattern: "implementation"
published: true
published_at: "2026-12-25 07:00"
cover_image: https://raw.githubusercontent.com/liatris000/zenn_create/main/images/20261225-autocompact-window-measure_thumbnail.png
---

:::message
この記事は、Claude Codeを執筆支援に使った "週1本書く" 取り組みの一環で書いています。

- 目的: 自分のAI活用キャッチアップ。仕組み自体も毎月アップデートしていきます
- 体制: 題材選定・実装・下書きをClaude Codeで補助し、動作確認と編集を経て人が公開を判断
- 方針: Zennのガイドラインに真摯に向き合い、運営から指摘や警告があれば即座に取り組みを停止します

仕組みの全貌は[こちらの設計記事](https://zenn.dev/liatris/articles/20260701-zenn-kickoff)にまとめています。
:::

Claude Code の自動コンパクトが、1M モデルでも 400K の手前で走るようになった。[変更履歴](https://code.claude.com/docs/en/changelog)の 2.1.334 にはこう書かれている。

> Changed auto-compact's per-model auto setting to near 400K on most current 1M models, `-p` and SDK runs too (rolling out; on now with third-party providers or telemetry off); see `/autocompact`

[Issue #113413](https://github.com/anthropics/claude-code/issues/113413) には、長い作業の途中で文脈が失われるという声が集まっている。

> Compacting at ~367K throws away working context partway through a task, which is exactly what 1M context is supposed to prevent.

1M に戻す方法は公式ドキュメントにある。ただ、戻すべきかは自分のセッションがどこまで伸びるかで決まる。そこで、手元のログから窓の大きさごとのコンパクション回数を数えるスクリプトを書いた。

```mermaid
flowchart LR
  A["~/.claude/projects<br/>のログ(jsonl)"] --> B["リクエストごとの<br/>文脈の大きさ"]
  A --> C["実際の<br/>コンパクション位置"]
  B --> D["窓を変えて再生<br/>400K / 550K / 1M"]
  C --> D
  D --> E["窓ごとの回数"]
  D --> F["1 リクエストあたりの<br/>平均トークン"]
```

## ログのどこに文脈の大きさが残っているか

ログの `assistant` 行には usage が付いている。次の 3 つを足すと、そのリクエストが運んだ文脈の大きさになる。

```text
input_tokens + cache_read_input_tokens + cache_creation_input_tokens
```

気をつけたいのは、1 回の応答が複数の行に分かれることだ。この記事を書いているセッションの冒頭では、3 回の応答が 9 行になっていた。どの行にも同じ usage が入っているので、`message.id` で重複を除かないと数が膨らむ。

コンパクションの境界も 1 行として残る。2.1.354 で実際にコンパクションを起こして確かめた行から、関係する項目だけを抜き出すとこうなる。

```json
{
  "type": "system",
  "subtype": "compact_boundary",
  "compactMetadata": {
    "trigger": "auto",
    "preTokens": 370879,
    "postTokens": 19203
  }
}
```

`postTokens` を「コンパクション直後の大きさ」として使うと、実際より小さく見積もってしまう。上の例で次に送られたリクエストは 31,097 トークンあった。再生には、境界の次のリクエストの実測値を使うことにした。

## 窓の大きさを変えて再生する

公式ドキュメントによると、発動点は 400K の窓で約 367K、1M の窓で約 967K になる。どちらも差は 33K なので、発動点を「窓 - 33,000」と置いた。

再生は次の関数で行う。記録された増分を積み上げ、発動点に届いたら縮める。

```python:compact_replay.py（抜粋）
RESERVE = 33_000


def replay(steps: list[int | None], window: int, after: int) -> tuple[int, list[int]]:
    threshold = window - RESERVE
    count = 0
    current = 0
    previous: int | None = 0
    sizes: list[int] = []
    for step in steps:
        if step is None:  # 実際にコンパクションが起きた位置
            previous = None
            continue
        growth = 0 if previous is None else step - previous
        previous = step
        current = max(current + growth, 0)
        if current >= threshold:
            count += 1
            current = min(after, current)
        sizes.append(current)
    return count, sizes
```

`after` には、ログにある「境界の次のリクエスト」の中央値を入れる。コンパクションが 1 回も無いログでは測れないので、仮に 30,000 と置く。

これは近似で、コンパクション後にファイルを読み直す分や、要約を作る分のトークンは入らない。小さい窓で記録したログから大きい窓を見積もると、縮んだときに失われた増分が分からず、少なめに出る。

全体は成果物リポジトリに置いた。Python の標準ライブラリだけで動き、ログの中身は表示しない。

@[github](https://github.com/liatris000/liatris-20261225-autocompact-window-measure)

```bash
git clone https://github.com/liatris000/liatris-20261225-autocompact-window-measure.git
cd liatris-20261225-autocompact-window-measure
python3 compact_replay.py
```

## 再生は実際の回数と合うか

近似のまま設定を決めるのは不安なので、同じ作業を 3 つの窓で実際に走らせた。`claude -p` の Haiku 5.5 に、合成したテキスト 44 個を順に読ませるだけの作業だ。窓は `--autocompact` で指定した。

| 窓 | 実走の回数 | 1M の記録から再生した回数 | 実走の平均トークン | 再生の平均トークン |
|---|---|---|---|---|
| 400K | 3 | 3 | 183,498 | 179,768 |
| 550K | 2 | 2 | 276,090 | 262,133 |
| 1M | 1 | 1 | 450,805 | 478,679 |

平均トークンは 1 リクエストあたりの値で、実走とのずれは 2〜6% だった。回数は 3 つとも一致したので、窓を選ぶ材料には使えると判断した。ただし、同じ大きさのファイルを読み続ける単純な作業での結果で、実際の開発作業では突き合わせていない。

Claude Code が出力する `total_cost_usd` は、400K で 1.53、550K で 1.93、1M で 2.33 だった。こちらも窓が大きいほど増えている。この作業では、回数を 3 回から 1 回に減らす代わりに費用が約 1.5 倍になっている。

## 定期実行は、もともと 400K ではなかった

検証では、窓を指定しない実行も走らせた。文脈は 400K の手前で縮むはずだったが、そのまま伸び続け、973,647 トークンで初めてコンパクションが走った。この環境には発動点を割合で下げる `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=80` が入っていたので、検証の実行では外してある。

当てはまる条件は[公式ドキュメントの例外の表](https://code.claude.com/docs/en/model-config#sessions-that-run-past-400k-on-auto)にあった。クラウドの定期実行では、既定の窓が 1M になる。

> You run a Desktop scheduled task, a cloud scheduled task, or a session in a self-hosted environment

この記事はクラウドの定期実行で書いていて、検証もその中で走らせた。変更履歴の「`-p` and SDK runs too」だけを読んで、ここも 400K になったと思い込んでいた。

## 400K のままにするか、戻すか

判断には、文脈の最大値（`max`）、実際に起きたコンパクションの回数（`actual`）、窓ごとに再生した回数を使う。

`max` だけでは足りない。400K で動いたログは、367K の手前で縮んだあとの記録かもしれないからだ。上の検証でも、400K で走らせたログの最大は 363,773 トークンだったが、コンパクションは 3 回起きていた。

| ログの状態 | 決めること |
|---|---|
| `max` が 367K に届かず、`actual` も 0 | 何もしない。400K でも 1M でも回数は同じ |
| 400K で回数が増え、作業の途中で切れると困る | 550K か 1M に上げる |
| 400K で回数は増えるが、区切りのよい作業が多い | 400K のまま。平均トークンが小さく済む |

この定期実行は 1 行目に当たる。このセッションは検証を終えた頃の 14 リクエストの時点で最大 138,769 トークンで、どの窓でも 0 回だった。前日のセッションも約 150K までだったので、設定は変えないことにした。

手元のログは対象に入れていない。定期実行の環境から読めるのは、そのセッションの記録だけだからだ。対話で長く使う場合は、そのログで数え直す必要がある。

戻す場合は、効く範囲で方法を選ぶ。

| 範囲 | 方法 |
|---|---|
| 今のモデルだけ | `/autocompact 1M` |
| すべてのモデル | `settings.json` の `autoCompactWindow` |
| 1 回の起動だけ | `claude --autocompact 1M` |
| スクリプトやクラウド環境 | `CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000` |

複数を設定したときの優先順位は、公式ドキュメントにこう書かれている。

> Unless Claude Code ignores the value, the variable takes precedence over the command, the flag, and the `autoCompactWindow` setting.

設定したのに効かないときは、環境変数が残っていないかを先に見るとよい。

窓を 1M に戻すかどうかは、自分のログの最大値が 367K に届いているか、コンパクションがすでに起きているかを見て決める。どちらも無ければ、この変更は自分のセッションには影響していない。
