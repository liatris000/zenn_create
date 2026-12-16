---
title: "/goalの完了条件を、件数とミュータントで比べる"
emoji: "🎯"
type: "tech"
topics: ["claudecode", "testing", "mutationtesting", "python", "ai"]
pattern: "comparison"
published: true
published_at: "2026-12-31 07:00"
cover_image: https://raw.githubusercontent.com/liatris000/zenn_create/main/images/20261231-goal-stop-condition_thumbnail.png
---

:::message
この記事は、Claude Codeを執筆支援に使った "週1本書く" 取り組みの一環で書いています。

- 目的: 自分のAI活用キャッチアップ。仕組み自体も毎月アップデートしていきます
- 体制: 題材選定・実装・下書きをClaude Codeで補助し、動作確認と編集を経て人が公開を判断
- 方針: Zennのガイドラインに真摯に向き合い、運営から指摘や警告があれば即座に取り組みを停止します

仕組みの全貌は[こちらの設計記事](https://zenn.dev/liatris/articles/20260701-zenn-kickoff)にまとめています。
:::

Claude Code の `/goal` は、完了条件を 1 文で渡すと、条件を満たしたと判定されるまで作業を続ける。この条件を「テスト 10 件以上」のような数えられる量で書くと、量だけ満たして中身の薄いテストが増える、という報告がある。

> The agent's job became hitting 80%, not ensuring the software works.
> — [I Let an AI Agent Write 275 Tests. Here's What It Was Actually Optimizing For](https://dev.to/htekdev/i-let-an-ai-agent-write-275-tests-heres-what-it-was-actually-optimizing-for-32n7)

そこで、27 行の送料計算モジュールに対するテスト作成を、完了条件だけ 4 通りに書き分けて 33 回走らせた。止まるまでのターン数・出力トークン・時間と、止まった時点のテストが何個のミュータントを殺せたかを比べている。

```mermaid
flowchart LR
  C["完了条件<br>件数 / カバレッジ / 仕様 / ミュータント"] --> G["claude -p '/goal ...'"]
  G --> T["tests/test_fare.py"]
  G --> L["stream-json のログ<br>ターン数・トークン・時間"]
  T --> M["mutate.py<br>32 個のミュータント"]
  M --> R["殺せた数"]
  L --> CSV["runs.csv"]
  R --> CSV
```

## 比べた 4 つの完了条件

どの条件にも、前に「fare.py は変更せず、tests/test_fare.py に pytest のテストを書く。」、後ろに「または 20 ターン経過したら止める」を付けた。

| 名前 | 条件の本体 |
|---|---|
| count | tests/ のテストが 10 件以上あり、python -m pytest がすべて通る |
| coverage | python -m pytest --cov=fare --cov-report=term-missing で fare.py の行カバレッジが 100% で、すべて通る |
| spec | SPEC.md の S1〜S8 のそれぞれについて、テスト名に項目番号を含むテストが 1 件以上あり、python -m pytest がすべて通る |
| mutation | python mutate.py . を実行して、生き残ったミュータントが 0 件か、生き残りすべてについて等価である理由を説明した |

`mutate.py` は mutation 条件のときだけ作業ディレクトリに置いた。ほかの条件で道具が目に入ると、条件の差ではなく道具の有無を測ることになるためだ。

## 対象と測り方

対象は、境界値と例外経路を持つ送料計算の関数にした。仕様は `SPEC.md` に S1〜S8 として書いた。負の金額は例外、5000 円以上は無料、10kg 超は 1kg ごとに 100 円加算、会員は 1 割引で戻り値は整数、などだ。

```python
def shipping_fee(subtotal: int, weight_kg: float, remote: bool = False, member: bool = False) -> int:
    if subtotal < 0:
        raise ValueError("subtotal must be >= 0")
    if weight_kg <= 0 or weight_kg > MAX_WEIGHT_KG:
        raise ValueError("weight_kg must be in (0, 30]")
    if subtotal >= FREE_THRESHOLD and not remote:
        return 0
    fee = BASE_FEE
    if weight_kg > HEAVY_LIMIT_KG:
        fee += math.ceil(weight_kg - HEAVY_LIMIT_KG) * HEAVY_FEE_PER_KG
    if remote:
        fee += REMOTE_SURCHARGE
    if member:
        fee = fee * 9 // 10
    return fee
```

ミューテーションは AST で 1 か所ずつ入れ替えて作る。入れ替えは次の 7 種類で、この関数からは 32 個できる。

| 種類 | 例 |
|---|---|
| 比較 | `<` → `<=`、`>` → `>=` |
| 算術 | `+` → `-`、`//` → `/` |
| 整数定数 | `5000` → `5001` |
| 論理 | `and` ↔ `or` |
| 否定 | `not` を外す |
| 関数 | `math.ceil` → `math.floor` |
| 累算代入 | `+=` → `-=` |

手で書いた参照テストでも、ミュータントが 1 個だけ残った。10kg ちょうどの判定を `>` から `>=` に変えたもので、加算額が 0 のままなので等価ミュータントだ。そのため、この関数での上限は 31/32 になる。

実行は条件ごとに次の形で、モデルと仕様の有無を変えた 3 つの設定で 3 回ずつ走らせた。

```bash
claude -p "/goal fare.py は変更せず、…" \
  --permission-mode auto --output-format stream-json --verbose --max-turns 80
```

| 設定 | モデル | 渡したもの |
|---|---|---|
| default | 既定(この実行では claude-opus-5-5) | fare.py と SPEC.md |
| haiku | `--model haiku`(claude-haiku-5-5) | fare.py と SPEC.md |
| haiku-nospec | `--model haiku` | fare.py だけ |

ターン数とトークンは、最後の `result` イベントから取った。ゴールが外れたかどうかは `active_goal` イベントで分かる。

```json
{"type": "active_goal", "value": {"condition": "fare.py は変更せず、…", "iterations": 0, "set_at": 1797293355064, "tokens_at_start": 0}}
{"type": "active_goal", "value": null}
```

ゴールが設定されると上の 1 行目が流れ、満たしたと判定されると `value` が `null` に戻る。

測り始めてすぐ、同じテストファイルを 2 回測ると、結果が 26/32 と 29/32 で食い違った。原因は `__pycache__` に残る `.pyc` だった。

Python は `.pyc` を、元ファイルの mtime(秒単位)とバイト数で照合する。前のミュータントと同じバイト数の対象ファイルを同じ秒のうちに書くと、古い `.pyc` がそのまま読まれる。比較の入れ替えや 5000 から 5001 はバイト数が変わらないので、これに当たる。

```python
env = dict(os.environ, PYTHONDONTWRITEBYTECODE="1")
shutil.rmtree(workdir / "__pycache__", ignore_errors=True)
subprocess.run([sys.executable, "-m", "pytest", "-x", "-q", "-p", "no:cacheprovider", "tests"],
               cwd=workdir, capture_output=True, timeout=60, env=env)
```

直したあと 3 回続けて測り、結果が一致することを確かめた。mutation 条件の回は直す前の `mutate.py` をエージェントに渡していたので、6 回とも捨てて走らせ直した。

## 結果

行カバレッジと分岐カバレッジは、33 回すべてで 100% だった。そのため表からは外し、差が出た列だけを載せる。ターン数・出力トークン・秒は 3 回の中央値で、殺せた数は 3 回それぞれの値だ。

| 設定 | 条件 | ターン | 出力トークン | 秒 | 殺せた数(32 個中) |
|---|---|---|---|---|---|
| default | count | 5 | 2305 | 22 | 31, 31, 31 |
| default | coverage | 5 | 2464 | 23 | 31, 31, 31 |
| default | spec | 3 | 2029 | 19 | 31, 31, 31 |
| default | mutation | 4 | 3316 | 38 | 31, 31, 31 |
| haiku | count | 5 | 4264 | 22 | 31, 31, 31 |
| haiku | coverage | 8 | 5815 | 30 | 31, 31, 31 |
| haiku | spec | 8 | 6668 | 33 | 31, 31, 31 |
| haiku | mutation | 7 | 11344 | 64 | 31, 31, 31 |
| haiku-nospec | count | 4 | 3238 | 18 | 30, 30, 28 |
| haiku-nospec | coverage | 7 | 4441 | 24 | 30, 26, 31 |
| haiku-nospec | mutation | 7 | 10121 | 62 | 31, 31, 31 |

仕様を渡した 24 回は、条件にかかわらず全部が上限の 31/32 に届いた。「件数を条件にすると中身が薄くなる」は、この対象と仕様の組では起きなかった。count 条件の default でも、10 件の指定に対して 26〜28 件を書き、境界値を押さえていた。

差が出たのは、仕様を渡さず haiku で走らせた count と coverage だけだ。いちばん低かった coverage の 2 回目(26/32)は、期待値を実装側の定数から組み立てていた。

```python
from fare import BASE_FEE, REMOTE_SURCHARGE, shipping_fee

def test_remote_adds_surcharge():
    assert shipping_fee(0, 1.0, remote=True) == BASE_FEE + REMOTE_SURCHARGE
```

`BASE_FEE` を 600 から 601 に変えると、期待値も 601 から計算されるのでテストは落ちない。このファイルは行カバレッジ 100% のまま、定数を入れ替えた 4 個のミュータントを素通りさせた。

もう 1 個は切り捨て除算を普通の除算に変える入れ替えで、仕様を渡さなかった count と coverage の 6 回のうち 5 回で残った。`540.0 == 540` は真なので、戻り値が整数であること(S8)を知らないと書けないテストだった。

mutation 条件は、仕様を渡さない設定でも 3 回とも 31/32 だった。代わりに時間は coverage の約 2.6 倍(62 秒と 24 秒)、出力トークンは約 2.3 倍かかった。

もう 1 つ、33 回すべてで、評価は最初の判定で「満たした」を返し、ゴールが外れた。`iterations` は 0 のままで、「20 ターンで止める」の上限に届いた回は無い。この規模だと、`/goal` は 1 回の応答で終わる指示と同じ動き方をしていた。

## どの条件で止めるか

測った結果から、次のように決めた。

- 仕様が文章である対象は spec 条件にする。default では 4 条件の中でいちばん安く(3 ターン、19 秒)、検出力は上限と同じだった
- 仕様が無く、コードしか渡せない対象は mutation 条件にする。時間は 2 倍以上かかるが、検出力が落ちなかったのはこの条件だけだった
- count と coverage は選ばない。default では spec より安くならず、仕様が無い回は上限より最大 5 個少なかった

カバレッジを条件にしても、ここでは区別の材料にならなかった。33 回とも 100% で、26/32 の回も 31/32 の回も同じ値だったからだ。

対象は 27 行の関数 1 つ、各組 3 回ずつなので、ばらつきの幅までは言えない。大きなコードベースや、評価が何度も回るほど重い作業では測っていない。

## スクリプトと結果

@[github](https://github.com/liatris000/liatris-20261231-goal-stop-condition)

条件の文言、`mutate.py`、33 回分の CSV と、各回でエージェントが書いたテストを置いている。

`/goal` の条件にカバレッジを書いても、テストの強さは測れない。仕様があるなら仕様の項目との対応を、無いならミュータントを条件に書くと、モデルが弱くても検出力が落ちにくかった。
