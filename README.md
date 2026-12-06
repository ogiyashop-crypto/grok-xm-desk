# XM Desk

A multi-agent limit-order pipeline for USDJPY and GOLD, built with [Grok Bot](https://grok.com).

Specialized bots turn a broker snapshot into a short debate, a scored case, and at most one limit ticket. A single Risk agent may mark that ticket `approve=yes` only against fixed rules: 1% risk per trade, 4% per day, a lot cap of 1, no same-direction add-on, and flatten-and-reverse (ドテン) only with a minimum hold-time guard. No bot logs into the broker. Only a MetaTrader 5 Expert Advisor can send an approved order.

This repository is a **process showcase**. It documents roles, file contracts, and safety boundaries. It does not include account numbers, credentials, or verified P&L or win-rate figures.

---

# XMデスク

Grok Bot で組んだ、USDJPY と GOLD の指値パイプラインです。判断はボット、送信は MT5 の EA に分けています。ボットはブローカーにログインしません。

いま公開しているのは、仕組みの説明です。検証済みの損益や勝率は載せていません。

## ねらい

相場の「材料を整理する」「主張する」「採点する」「チケットを書く」「固定規則で承認する」「注文を送る」を、別の担当に分けます。途中の受け渡しはチャットに本文を貼らず、決まったファイルへ1行で渡します。

常に守る約束は次の5つです。

1. 同じチケット ID は二度送らない。
2. 同じ銘柄に、自分の注文か建玉は同時に1つまで。同じ方向は重ねない。反対方向が来たら、既存を閉じて入れ替える（ドテン）。
3. 見出しや指標などの材料が欠けていれば出さない。
4. 1回の損失は残高（残高と有効証拠金の小さい方）の 1% 以内、1日の損失は当日開始残高の 4% 以内（未決済分を含む）。ロット上限は 1。
5. 規則を変えるのは人だけ。改善役は提案まで。

現行のファイル契約は **1.24**（2026-11-19 に EA とボット側の版をそろえた）です。損失上限とロット上限は契約 1.20 から変えていません。見送り条件の版 `rules_version` は別番号で、現行は `2026-10-28.1` です。

## 流れ

```mermaid
flowchart TD
  Human["人: rules.txt / halt.txt / 提案の採否"]
  Fetcher["取得役: 見出しと指標"]
  EA["MT5 EA: snapshot と book を書く / 注文を送る"]
  Analyst["Analyst: 事実を4節に整理 / 関門 §14"]
  Bull["Bull: 買い主張 最大3"]
  Bear["Bear: 売りまたは見送り 最大3"]
  Fac["Facilitator: 討論を採点して case を書く"]
  Trader["Trader: 指値チケットを1枚だけ書く"]
  Risk["Risk: 唯一の承認者 / 固定規則"]
  Improve["改善役: 決済後の点検と提案"]

  Fetcher -->|headlines / events| EA
  EA -->|snapshot_銘柄.txt| Analyst
  Analyst -->|通らない回は記録だけ| Skip["skip_銘柄.txt"]
  Analyst -->|reports と snapshot の場所を1行で| Bull
  Analyst -->|同じ1行| Bear
  Bull -->|debate_bull_銘柄.txt| Fac
  Bear -->|debate_bear_銘柄.txt| Fac
  Fac -->|case_銘柄.txt| Trader
  Fac -->|次の関門用に stance を残す| Analyst
  Trader -->|ticket_銘柄.txt| Risk
  Human -->|rules / halt| Risk
  Human -->|rules / halt| EA
  Risk -->|verdict_銘柄.txt| EA
  EA -->|承認済みだけ送信| Broker["ブローカー"]
  EA -->|book / result| Improve
  Skip --> Improve
  Improve -->|rules_proposal.txt| Human
```

Analyst が関門で止めた回は、Bull にも Bear にも渡りません。Facilitator は同じ銘柄の両方の討論が、同じ `snapshot_asof` でそろってから採点します。片方だけなら待ち、片側採点になったときは確信度の下限を上げます。

## 役割

| 役 | 仕事 | しないこと | 主な出力 |
| --- | --- | --- | --- |
| 取得役 | 見出し 1〜3 行と、当日〜翌朝の重要指標を書く。設計上の実行は平日 08:00・12:00・16:00・20:00（JST） | 売買判断、発注 | `headlines_銘柄.txt`、`events.txt` |
| Analyst | `snapshot_銘柄.txt` だけを読み、4節（technical / news / sentiment / drivers）に事実を整理する。関門（後述）を通った銘柄だけ下流へ渡す。判断語（買い・売り）は書かない | 売買判断、発注、ニュース検索、ブローカーへのログイン | `reports_銘柄.txt`、`skip_銘柄.txt`、`analyst_state_銘柄.txt` |
| Bull | 買い主張を最大 3 つ書く。各主張に無効化条件と、reports から引いた不利な事実を 1 つ付ける | 新規検索、発注、ブローカーへのログイン | `debate_bull_銘柄.txt` |
| Bear | 売りまたは見送りを最大 3 つ書く。無効化と不利な事実は Bull と同じ。売りには 4 時間足の基準線がある（後述） | 新規検索、発注、ブローカーへのログイン | `debate_bear_銘柄.txt` |
| Facilitator | 討論を採点し、`stance` を `buy` / `sell` / `no_trade` のどれか 1 つに決める。`no_trade` でも case は書く（次の関門が stance を読むため） | 発注、新しい材料の追加、ブローカーへのログイン | `case_銘柄.txt` |
| Trader | 指値チケットを 1 枚だけ書く（契約 1.24）。ロットは書かない | 送信、枚数の決定、成行の記載、ブローカーへのログイン | `ticket_銘柄.txt` |
| Risk（唯一の承認者） | 設計書の固定規則だけで検査し、`approve=yes` か `approve=no` を書く。規則をその場で緩めない | 発注、ブローカーへのログイン。人間の承認 ID は待たない | `verdict_銘柄.txt`、`risk_log_銘柄.txt` |
| 改善役 | book と result、見送り記録を読み、見送りや却下の件数を数える。見送り条件の変更案だけ書く | 規則の適用。ロット・損切り・承認条件・日次上限の変更 | `rules_proposal.txt` |
| 人 | 提案の採否、`rules.txt` の更新、緊急停止（`halt.txt`） | — | `rules.txt`、`halt.txt` |
| EA | snapshot と book を書き、承認済みチケットを直前に再確認して送る。通常は指値。ドテンのときだけ成行 | 売買判断 | `snapshot_銘柄.txt`、`book_銘柄.txt`、注文送信 |

取得役と改善役の役割は設計書（2026-11-04 版）にあります。Analyst から Risk までの受け渡しと関門は、現行スキル（契約 1.24）を正とします。

## 関門と採点（要約）

**Analyst（設計書 §14）**は、自分の相場観では止めません。止めてよいのは次の種類だけです。

- `halt` / `data`: 停止指示がある、snapshot が無い・読めない、`data_ok` が真でない、または `asof` が 15 分より古い。
- `info_missing`: news か drivers が欠ける（見出しや指標が fallback・空など）。ただし、今後の指標が無いこと（`event_source=none` かつ次の指標が空）だけでは止めません。
- `unchanged`: 建玉の向き、見出しの時刻、次の指標、規則の版が前回と同じで、前回の case が `no_trade` のとき。前回がチケットまで進んだあと、ファイルが読めないとき、4 時間足が確定した直後の回は、同じでも最後まで流します。

`no_direction` と `same_side` で Analyst が止める案は、この版では使っていません。snapshot に「technical の方向」が無く、Analyst は方向を判断しないためです。

毎時の回は、通っても止まっても `skip_銘柄.txt` に 1 行残します。改善役が後から件数を数えられます。

**Bear の売り基準線**（USDJPY と GOLD で共通）は、次を両方満たすときだけ売り主張を出します。満たさなければ見送りです。

- bid が「4時間足 MA20 − 4時間足 ATR の半分」を下回る
- 4時間足 RSI14 が 47 未満

値はすべて、その銘柄の snapshot から取ります。売りスワップが大きい銘柄では、18 時間を超える保有の売りは見送りに変えます。

**Facilitator**は、news と drivers が両方そろっていること、スプレッドが上限以内（USDJPY 3.2 pips、GOLD 7.2 pips）、確信度が下限以上（両側 0.45、片側 0.55）を見ます。同じ方向の注文・建玉があれば `no_trade`、反対方向ならドテン候補として採点を続けます（ドテンの可否と 60 分の待ちは Risk と EA が見ます）。指標の前後で送らない判定は、Facilitator ではなく Risk と EA の担当です。sentiment の欠測は数えません（入力が無いと決まっているため）。

**Trader**は `type=limit` だけを書きます。買いは `entry` を ask 以下・損切りは entry より下、売りは `entry` を bid 以上・損切りは entry より上。損切り幅の下限は USDJPY 25 pips、GOLD 150 pips。利確幅は損切り幅の 1.5 倍以上。期限は snapshot 時刻のちょうど 30 分後（UTC）。`qty_lot` と `approve` は書きません。

チケットの形は次のとおりです（数値はスキルに載っている書式例で、実注文ではありません）。

```text
id=USDJPY-261028T0300-1
rules_version=2026-10-28.1
symbol=USDJPY
type=limit
side=buy
entry=152.340
stop=152.090
target=152.715
conviction=0.52
one_sided=0
snapshot_asof=2026-10-28T03:00Z
expires_at=2026-10-28T03:30Z
end=1
```

## ファイル契約

書く役はファイルにつき 1 つです。ボット同士が渡すファイルと、EA が読むファイルは分けています。

| ファイル | 書く役 | 読む役 | 備考 |
| --- | --- | --- | --- |
| `snapshot_銘柄.txt` | EA | Analyst、Bull、Bear、Facilitator、Trader、Risk | 価格、テクニカル、見出しと指標の取り込み結果、建玉の向き、口座の要約（公開リポジトリには実値を置かない） |
| `headlines_銘柄.txt` / `events.txt` | 取得役 | EA（snapshot に取り込む） | Analyst は見出し・指標ファイルを直接開かず、snapshot だけを読む |
| `reports_銘柄.txt` | Analyst | Bull、Bear、Facilitator | 4節。関門を通ったときだけ書く |
| `skip_銘柄.txt` | Analyst | 改善役など | 追記のみ。`時刻UTC\|銘柄\|skip または run\|理由` |
| `analyst_state_銘柄.txt` | Analyst | Analyst（次回の関門） | 前回最後まで流した回の比較用 |
| `debate_bull_銘柄.txt` / `debate_bear_銘柄.txt` | Bull / Bear | Facilitator | 主張は最大 3。`snapshot_asof` を写す |
| `case_銘柄.txt` | Facilitator | Trader、Analyst（次回の stance） | `no_trade` でも上書きする |
| `ticket_銘柄.txt` | Trader | Risk | 指値 1 枚。`end=1` が無いファイルは書きかけとして読まない |
| `verdict_銘柄.txt` | Risk | EA | チケット全文に `approve=yes` または `approve=no` を足す |
| `book_銘柄.txt` / `result_銘柄.txt` | EA | Facilitator、Risk、改善役 | 注文・建玉の出来事と、決済後の結果 |
| `rules.txt` | 人 | Risk、EA など | 見送り条件と `rules_version` |
| `rules_proposal.txt` | 改善役 | 人 | 変更案。自動では採用しない |
| `halt.txt` | 人 | 各役、EA | あれば新規を止める |
| `risk_log_銘柄.txt` | Risk | 改善役など | 承認結果の 1 行記録 |

書きかけや同期途中を読まないよう、EA 側のファイルは末尾を `end=1` にしてから正式名へ置き換えます。`end=1` が無いファイルと、同期が作る競合コピーは読みません。時刻はファイルの中では UTC（末尾 Z）にそろえます。

## 安全設計

判断と発注の境界を、ファイルと担当で固定しています。

- **ボットは注文を送らない。** どの役もブローカーにログインしません。送信できるのは MT5 の EA だけです。
- **Risk がチケットの唯一の承認者。** 届いたチケットを、その場の裁量ではなく固定規則だけで見ます。規則を緩めません。人間の承認 ID を待って `approve=yes` にする方式ではありません。人が持つのは、規則そのもの（`rules.txt`）、緊急停止（`halt.txt`）、改善案の採否です。
- **打切りと再試行を分ける。** 損切りの向きや幅、利確比、日次損失、同じ方向の建玉、期限切れ、版の不一致などは打切り（その ID は再利用しない）。スプレッド、指標の 30 分前〜15 分後、ドテン先の 60 分未経過、市場の閉場、指値の突き抜けなどは、期限まで EA がやり直します。
- **ドテンは別扱い。** 反対方向があるとき、EA は既存を閉じてから成行で建てます。建玉は約定から 60 分未満なら入れ替えません。未約定の反対指値は、時間に関係なく取り消して入れ替えられます。損切り幅・利確幅・ロットは、送る直前の価格で測り直します。
- **ロットは Risk も EA も同じ式で見る。** 計画損失を 1% に収め、ロット刻みで切り捨て、上限 1 を超えない。Trader は枚数を書きません。最終計算は EA が送信直前に行います。
- **人が止まれる。** `halt.txt` があれば、途中の役は止まり、Risk も承認しません。

Risk の検査項目の全文は、[`examples/fx-risk-rules.md`](examples/fx-risk-rules.md) にあります（経路や内部メモを除いた公開用の抜粋です）。

## Built with Grok Bot

このデスクは、[Grok Bot](https://grok.com) の複数体を役割ごとに分けて動かしています。

- **1役 1 スキル。** 読んでよいファイル、書いてよいファイル、やってはいけないこと（検索、発注、ログイン、ロット決定など）をスキルに書いてあります。
- **受け渡しは 1 行。** 例: `契約1.24 USDJPY run: xm-desk/reports_USDJPY.txt と snapshot_USDJPY.txt を読んで`。本文をチャットに貼らないので、会話が膨らみにくいです。
- **共有フォルダが API。** ボット間の中間ファイルはデスク用の作業フォルダに置きます。EA が読む snapshot・verdict・book は、MT5 が触れる Files フォルダへ同期します。
- **定時と待ち受けを分ける。** 取得役・Analyst・改善役は設計上の定時で動き、Bull / Bear / Facilitator / Trader / Risk は、上流からの 1 行を受けて動きます。
- **実行はモデルの外。** 承認済みでも、ボットは発注しません。最後の確認と送信は EA です。

申請枠は [Grok for Builders](https://grok.com/builders) 向けの公開用サンプルです。

## この公開に含めていないもの

- 口座番号、残高、損益、勝率、バックテストの数字
- ブローカーのログイン情報、API キー、トークン、内部の絶対パス
- 実在する snapshot・ticket・verdict の中身（価格や口座の実値を含むため）

成績の検証が公開できる形でそろったら、そのとき別途まとめます。いまはプロセスの紹介です。
