# fx-risk 規則（公開用抜粋）

契約 1.24 / 設計書 2026-11-04 版 §5〜§9 に沿った、Risk 役の固定規則です。内部の絶対パスや同期先の実装メモは除いてあります。

この手順の実行者は**唯一の承認者**です。ルールをその場で緩めません。発注しません。ブローカーにログインしません。送信は MT5 の EA です。人間の承認 ID は待ちません。

## 使うとき

Trader から `ticket_銘柄.txt` を渡されたとき。

## 入力

- `ticket_銘柄.txt`（Trader）
- `snapshot_銘柄.txt`（EA）
- `book_銘柄.txt`（EA）
- `rules.txt`（人。現行の `rules_version`）。読めないときは `2026-10-28.1` を現行とする
- `halt.txt`（人）

正本でないコピー、競合コピー、`end=1` の行が無いファイル（書きかけ）は読みません。

## 前提チェック（設計書 §5）

snapshot が `data_ok=0`、または `asof_utc` が 3 分より古いときは承認しません。`approve=no`、`reason=data`。市場が閉まっているだけのときは、下の再試行（`data`）として扱います。

## 建玉の見方

- 1 日の回数制限は無い。当日に送ったかどうかでは却下しない。
- 同じ銘柄の自分の注文・建玉を book と snapshot から読み、チケットと同じ方向か反対方向かを分ける。
- 同じ方向の注文・建玉がある: 価格が良くても送らない（`same_side`、打切り）。
- 反対方向がある: ドテン扱い。EA が既存を閉じてから成行で建てる。下の「ドテンのとき」も見る。
- 何も無い: 通常の指値として扱う。

## 判断条件（§7 判断）

Facilitator が先に見る条件です。Risk に届いた時点で満たさなければ `approve=no` です。

- conviction ≥ 0.45（`one_sided=1` なら 0.55）（`conviction`）
- 同じ銘柄に同じ方向の注文・建玉が無い（`same_side`）

## 送信条件（§7 送信）

括弧内は `reason` です。

### 打切り

一つでも満たさなければ `approve=no`。その ID は再利用しません。

- 対象銘柄（ticket の `symbol` が snapshot の `symbol` と一致）で `type=limit`（`symbol_or_type`）
- ticket の `rules_version` が現行と一致（`version`）
- ID が book に既に無い。同じ ID を二度承認しない（`duplicate`）
- 同じ銘柄に同じ方向の注文・建玉が無い（`same_side`）
- `expires_at`（UTC）が snapshot の `asof_utc` より未来（`expired`）。`expires_at` は `snapshot_asof` ＋ 30 分が正
- 損切りが entry の逆側（買いは stop < entry、売りは stop > entry）（`stop_side`）
- 損切り幅 ≥ 下限（USDJPY 25 pips、GOLD 150 pips）（`stop_too_tight`）
- 損切り幅 ≤ `atr14_4h_pips` × 1.5（`stop_too_wide`）
- target があり、利確幅 ≥ 損切り幅 × 1.5（`rr_low`）
- 下のロット式の結果 ≥ `min_lot`（`lot_below_min`）
- `daily_closed_pnl` の損失 ＋ ドテンで閉じる建玉の含み損 ＋ `open_risk_ccy`（閉じる建玉の分は除く）＋ 今回のリスク（`risk_ccy`）≤ `day_start_balance` × 4%（`daily_loss`）
- `halt.txt` が無い（`halt`）

### 再試行

ここでは却下しません。打切りを全部通れば `approve=yes` とし、満たさないものを次の所有者へのメッセージに「再試行待ち: 理由」と書きます。EA が期限まで短い間隔で確かめ直します。

- 反対方向の注文・建玉があれば、先に決済・取消できる（`reverse_fail`）。決済できるかは EA が送る直前に確かめる。Risk はドテン扱いであることをメッセージに残す
- 反対方向の建玉は、約定（book の filled）から 60 分以上たっている（`min_hold`）。60 分未満、または約定時刻が読めないときは「再試行待ち: min_hold」。反対方向の未約定の指値は建玉ではないので、時間に関係なく入れ替えてよい
- `spread_pips` ≤ `max_spread_pips`（無ければ USDJPY 3.2、GOLD 7.2）（`spread`）。通常値超えだけでは見送らない
- `event_source` が none でなく、`event_blackout=0`（指標の 30 分前〜15 分後でない）（`event`）。`event_source=stale` は「指標不明」で、それだけでは却下も通過も決めない（`event_blackout` で判断する）
- 指値が現在値を突き抜けない（買いは entry < ask、売りは entry > bid）（`limit_through`）。ドテンのときは成行なので確かめない
- entry・stop・target が現在値から `stops_level_pips` 以上離れている（`stops_level`）
- `data_ok=1` で `market_open=1`（`data`）

旧版の「損切りはスプレッドの 4 倍以上」「指標 6 時間以内は却下」「回数制限で止める」は使いません。

## ドテンのとき（§9）

- EA はチケットの `type=limit` を成行で執行する。entry は参考値、stop と target はチケットの価格のまま使う。
- 損切り幅・利確幅・ロットは、EA が送る直前の価格から測り直して §7 で確かめる。Risk は snapshot の現在値（買いは ask、売りは bid）から測った幅で先に確かめる。
- 許容スリッページは通常スプレッド分（USDJPY 1.8、GOLD 4.0 pips）。超えたら EA は約定させず打ち切る。Risk はこの値を verdict に書かない。

## ロットとリスク（§8）

- `R = min(balance, equity) × 1%`
- `lot = min(1, floor_step(R ÷ ((損切りpips ＋ spread_pips) × pip_value_per_lot)))`。step は `lot_step`
- `risk_ccy = lot × (損切りpips ＋ spread_pips) × pip_value_per_lot`
- pip は snapshot の `pip_size`（USDJPY 0.01、GOLD 0.10）
- `risk_lot` と `risk_ccy` は参考値。EA は送る直前に自分で計算する

## 出力（`verdict_銘柄.txt`）

ticket の全行（`end=1` を除く）をそのまま写し、承認欄だけを足します。ticket の項目は直しません。`book_銘柄.txt` は EA が書くので、Risk は書きません。

承認のとき:

```text
approve=yes
risk_lot=
risk_ccy=
checked_at=
end=1
```

却下のとき:

```text
approve=no
reason=
checked_at=
end=1
```

あわせて `risk_log_銘柄.txt` の末尾に 1 行足します（消しません）。

```text
時刻UTC|銘柄|チケットID|approve=yes または no|送信はEA または reason|ドテンなら ドテン
時刻UTC|銘柄|-|新規停止|halt
```

## 検証

承認なら打切り条件を全部満たし、`risk_lot` ≤ 1 かつ `risk_ccy` ≤ R。却下なら `reason` がある。同じ ID を二度承認しない。同じ方向の注文・建玉があるのに承認していない。回数制限を理由に使っていない。送信しない。発注しない。ブローカーにログインしない。
