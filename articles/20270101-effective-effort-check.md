---
title: "Claude Codeのeffort、設定と実際の値を照合"
emoji: "🎚️"
type: "tech"
topics: ["claudecode", "claude", "ai", "python"]
pattern: "comparison"
published: true
published_at: "2027-01-01 07:00"
cover_image: https://raw.githubusercontent.com/liatris000/zenn_create/main/images/20270101-effective-effort-check_thumbnail.png
---

:::message
この記事は、Claude Codeを執筆支援に使った "週1本書く" 取り組みの一環で書いています。

- 目的: 自分のAI活用キャッチアップ。仕組み自体も毎月アップデートしていきます
- 体制: 題材選定・実装・下書きをClaude Codeで補助し、動作確認と編集を経て人が公開を判断
- 方針: Zennのガイドラインに真摯に向き合い、運営から指摘や警告があれば即座に取り組みを停止します

仕組みの全貌は[こちらの設計記事](https://zenn.dev/liatris/articles/20260701-zenn-kickoff)にまとめています。
:::

ユーザー設定の `settings.json` に `"effortLevel": "high"` と書いて Claude Code を走らせた。ログに残った effort は medium だった。エラーも警告も出ず、終了コードは 0 だった。

2.1.354 では、多くのプランと提供元で既定のモデルが Opus 5.6 と Sonnet 5.6 になった。この 2 つの effort は medium から始まる。[変更履歴](https://code.claude.com/docs/en/changelog)によると、Opus 5.5 や Sonnet 5.5 で保存した段は引き継がれない。

effort を書ける場所はいくつもあり、効かない場所に書いても気づきにくい。そこで、場所ごとに 1 回ずつ走らせて、書いた値とログの値を照合した。

```mermaid
flowchart LR
  A["設定ファイル<br/>ユーザー / プロジェクト"] --> E["claude -p を<br/>1 回ずつ実行"]
  B["起動フラグ・環境変数"] --> E
  C["skill・subagent の<br/>frontmatter"] --> E
  E --> F["セッションのログ<br/>(jsonl)の effort"]
  F --> G["書いた値と<br/>並べて照合"]
```

## 実際に使われた effort はログに残っている

ログは `~/.claude/projects` の下にある。`assistant` の行から関係する項目だけを抜き出すと、こうなっている。

```json
{
  "type": "assistant",
  "isSidechain": false,
  "effort": "medium",
  "message": {
    "id": "msg_...",
    "model": "claude-opus-5-6"
  }
}
```

subagent の行は `isSidechain` が true になり、別のファイルに書かれる。1 回の応答は複数の行に分かれるので、数えるときは `message.id` で重複を除く。

集計するスクリプトを成果物リポジトリに置いた。Python の標準ライブラリだけで動き、ログは読むだけで書き換えない。

@[github](https://github.com/liatris000/liatris-20270101-effective-effort-check)

```bash
git clone https://github.com/liatris000/liatris-20270101-effective-effort-check.git
cd liatris-20270101-effective-effort-check
python3 audit.py --days 7 --expect high
```

`--expect` に自分が設定したつもりの段を渡すと、それ以外で走ったセッションが並ぶ。この記事を書いている定期実行のセッションに使うと、9 件のリクエストがすべて medium だった。

## 場所ごとに 1 回ずつ走らせて照合する

照合では、手元の設定が混ざらないようにする必要がある。検証を始めた時点で、シェルには `CLAUDE_EFFORT=medium` が入っていた。Claude Code が Bash の子プロセスに自動で渡す変数だ。

そこで、ケースごとに空の設定ディレクトリとプロジェクトを作り、effort に関わる環境変数を外してから起動した。主な部分だけを載せる。

```python:probe.py（抜粋）
def run(case: Case, timeout: int) -> str:
    with tempfile.TemporaryDirectory(prefix="effort-probe-") as tmp:
        config, project = prepare(case, Path(tmp))
        env = {k: v for k, v in os.environ.items() if k not in SCRUB}
        env |= {"CLAUDE_CONFIG_DIR": str(config), **case.env}
        cmd = ["claude", "-p", case.prompt, "--model", case.model, "--output-format", "json", *case.flags]
        try:
            done = subprocess.run(cmd, cwd=project, env=env, stdin=subprocess.DEVNULL,
                                  capture_output=True, text=True, timeout=timeout)
        except subprocess.TimeoutExpired:
            return f"(失敗: {timeout} 秒で打ち切り)"
        if done.returncode != 0:
            return f"(失敗: {(done.stderr or done.stdout).strip()[:200]})"
        return describe(config / "projects")
```

結果を見てから解釈を合わせないように、公式ドキュメントから読み取った予想値を先にコードへ書いた。2.1.358 で 27 ケースを走らせ、すべて予想と一致した。

1 か所だけに書いたときの結果は次のとおり。Opus 5.6 と Sonnet 5.6 の両方で走らせ、同じ値になった。

| 書いた場所 | 書いた値 | ログの値 |
|---|---|---|
| なし | - | medium |
| ユーザー設定の `effortLevel` | high | **medium** |
| ユーザー設定の `modelSettings`（5.5 のモデル） | high | **medium** |
| ユーザー設定の `modelSettings`（5.6 のモデル） | high | high |
| プロジェクト設定の `effortLevel` | high | high |
| `--effort` | high | high |

## 書いたのに効かなかった置き方

太字の 2 行が、書いたのに効かなかった置き方だ。

1 行目は[設定リファレンス](https://code.claude.com/docs/en/settings-reference#effortlevel)に書かれている仕様で、不具合ではない。

> In your user settings file, `~/.claude/settings.json`, Claude Code ignores this key for Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2, and newer models.

同じキーに low と書いて Opus 4.8 で走らせると、ログも low になった。前のモデルで効いていた設定が、モデルの更新で効かなくなることがある。

2 行目が効かなかったのは、段がモデルごとに保存されるからだ。5.5 の欄に書いた値は 5.6 には使われない。

もう 1 つ、プロジェクト設定に `max` と書いた場合も medium で走った。このキーが受け付けるのは `xhigh` までで、このときも警告は出なかった。

## 複数の場所に書いたときの優先順位

Opus 5.6 で、2 か所に違う値を書いて走らせた。

| 組み合わせ | ログの値 |
|---|---|
| プロジェクト設定 high と、ユーザー設定の `modelSettings` low | high |
| `--effort low` と、プロジェクト設定 high | low |
| `CLAUDE_CODE_EFFORT_LEVEL=high` と、`--effort low` | high |
| ユーザー設定の `maxEffortLevel` medium と、`--effort high` | medium |
| skill の `effort: low` と、`--effort high` | low |
| `CLAUDE_CODE_EFFORT_LEVEL=high` と、skill の `effort: low` | high |

subagent は、本体と別の値になることがある。

| 本体の指定 | subagent の定義 | 本体 | subagent |
|---|---|---|---|
| `--effort high` | `effort: low` | high | low |
| `--effort high` | 指定なし | high | high |
| `--effort high` | `model: sonnet` だけ | high | **medium** |
| `CLAUDE_CODE_EFFORT_LEVEL=high` | `effort: low` | high | high |

3 行目は見落としやすい。本体を high で起動しても、別のモデルを使う subagent にはその指定が使われず、subagent はそのモデルの既定で走る。

## どこに書くと決めたか

表の結果から、用途ごとに置き場所を決めた。

| 用途 | 書く場所 | 理由 |
|---|---|---|
| 対話 | `/effort` で保存 | モデルごとに残る。新しいモデルに移ったら選び直す |
| 定期実行 | プロジェクトの `.claude/settings.json` | 5.6 の両モデルで効き、モデル名を書かなくてよい |
| 1 回だけの実行 | `--effort` | 設定ファイルより優先される |
| subagent | 定義の `effort` | モデルを変えると本体の指定が使われない |

環境変数は常用しないことにした。skill や subagent に書いた段まで上書きするので、環境変数を high にすると、軽い作業を low に分けておいても全部 high になる。

確かめたのは `-p` での実行だけだ。対話の `/effort` での保存は公式ドキュメントの記述に従っていて、自分では照合していない。ログの値が API に送られた値と同じかどうかも、通信の中身までは見ていない。

effort の設定が効いたかどうかは、設定ファイルを見ても分からない。モデルが新しくなったら 1 回走らせ、ログの `effort` を見てから使い始める。
