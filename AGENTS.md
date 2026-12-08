> 共通の規約は /Users/naoya-nakamoriq/Documents/Github/harness-pluginsv2/AGENTS.md にある。ここには、この repository だけの規則を置く。

# formal-verification

公開・インストール対象は package `formal-verification@formal-verification`（`./plugins/formal-verification`）一件で、公開入口は三つ、内部 skill は一つ置く。

- `choose-formal-method` は、問いを形式検証するか、するなら Alloy 6 と Quint のどちらで確かめるかを、問いが「ありえない形」か「ありえない順序」かで決める。三つの問い（同時に動く主体、メッセージの届き方、数値の進み方）による振り分け、両方にまたがる題材の分け方、Alloy を先に渡す順序は、この入口だけが持つ。集約の数では振り分けない。
- `verify-with-alloy` は、データの関係の不変条件と、一つのもののライフサイクルを Alloy 6 で確かめる。`verify-with-quint` は、同時実行、届き方、数値の進み方、長い実行を Quint で確かめる。どちらも、問いが自分の側に無いと分かったら `choose-formal-method` へ返し、振り分けを書き直さない。
- Alloy で確かめた不変条件は、Quint で同じ名前と意味の invariant として検査する。Quint の側ではデータの構造を最小限に抽象化し、同じ形を二つの道具で二重にモデル化しない。持ち越し方は `verify-with-quint` が持つ。
- 二つの検証の入口が共有する、緑の疑い方、反例を本番で起こりうるかで切り分けること、業務への問い方、報告の形は、内部 skill `interpret-model-results` が持つ。
- 確かめる性質と、反例のどちらを業務として正とするかは利用者が決め、grill の公開入口で問う。

Alloy の書き方、反例の読み方、ドメインモデリングとのつなぎ方は、書籍『形式手法によるドメインモデリングの入門と応用』に根拠を置く。Quint の文法、検査器、コマンドは、公式の文書と実物の `--help` で確かめたことだけを書き、版を添える。案件固有の名前、パス、決まりを、規約や判断例の正解にしない。
