# formal-verification

設計の問いを Alloy 6 と Quint に振り分け、モデルを書いて反例を探し、結果を設計と業務の決まりへ戻す、Claude Code と Codex の両方で使える plugin です。公開するのは `formal-verification@formal-verification` の一つの package で、入口は三つあります。

| 入口 | 扱う問い |
|---|---|
| `choose-formal-method` | モデルを書くか、書くなら Alloy 6 と Quint のどちらで確かめるか。両方にまたがる題材を問いで分ける |
| `verify-with-alloy` | 「ありえない形が作れてしまう」問い。データの関係の不変条件と、一つのもののライフサイクル |
| `verify-with-quint` | 「ありえない順序で起きてしまう」問い。複数の主体の同時実行、メッセージの遅延・重複・欠落・順序の入れ替わり、数値の進み方、長い実行 |

境界は、問いが形・順番を問うか、同時実行・届き方を問うかで引きます。集約の数では引きません。予約の状態遷移のように両方にまたがる題材は、一件が正しい順に遷移するかを Alloy で、二つのコマンドが同時に更新したらどうなるかを Quint で確かめ、Alloy で確かめた不変条件を Quint でも invariant として検査します。

Alloy の書き方、反例の読み方、ドメインモデリングとのつなぎ方は、書籍『形式手法によるドメインモデリングの入門と応用』から取っています。Quint の文法とコマンドは、公式の文書と Quint 0.35.0 の実物で確かめています。確かめる性質と、反例のどちらを業務として正とするかは利用者が決めることで、検証の入口は grill で問います。

## 配布構造

Codex の marketplace は `.agents/plugins/marketplace.json`、Claude Code の marketplace は `.claude-plugin/marketplace.json`、配布する package は `plugins/formal-verification` です。二つの検証の入口が共有する、モデルの結果の読み方は、内部 skill の `internal/interpret-model-results` にあります。

## 検証

`bash scripts/validate.sh` は、兄弟 checkout の `../harness-tools` による package の構造検査と CI workflow の検査を実行します。harness-tools の checkout が無ければ止まります。
