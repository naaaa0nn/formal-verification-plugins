# Alloy の探索を速くする型

Alloy は command ごとに範囲の中の例をすべて SAT ソルバーに渡す。ここにある型は、範囲と command の答えを変えずに、ソルバーが閉じる探索を減らす。

## 対称性を、位相順の fact で破る

範囲の中には、原子の名前を入れ替えただけの同型の例がたくさんあり、ソルバーはそれを別々に調べる。つながりが輪を作らない形なら、位相順に並べた例を一つだけ残し、ほかの並べ方を fact で除ける。

```alloy
open util/ordering[Slot]
sig Slot {}
sig Task in Slot { to: set Task }
fact slotPrefix { first in Task and all t: Task - first | t.prev in Task }
pred reachesAll { Task in first.*to }
pred acyclic { no t: Task | t in t.^to }
// 先頭から全部に着き、つながりが輪を作らない形にだけ、枠の順に沿わせる。
fact slotOrder { (reachesAll and acyclic) implies to in ^next }
```

この fact を置いてよいのは、次の三つがすべて成り立つときだけである。三つが成り立てば、例のある command には fact を満たす例が必ずあり、例の無い command は fact を足しても例が無いままなので、どの command の SAT と UNSAT も変わらない。この理由をモデルの冒頭に注記する。

- どの command も、実際に探す式が、fact を足す前から「先頭から全部に着き、輪を作らない」形を要求する。実際に探す式とは、run なら本体、check なら主張の否定である。`check { accepted implies P }` が探すのは `accepted and not P` なので、前件が要求すれば満たす。要求しない枝を持つ式（`acyclic or P`）は満たさない。
- そうした例を位相順に前の枠から置き直した例は、枠の順のほかは同じ形である。
- モデルが枠の順を読む所は先頭（`first`）だけである。業務の意味に枠の順を使う式があれば、置き直しで答えが変わりうる。

fact は、条件を満たす例にだけかかる、含意の形で書く。無条件に置くと、輪を拒む決まりだけが拒む例を探す run を足したときに、輪のある例が探索の前に消え、その決まりを誤って常に真にしても気付けない。

確かめ方は二つある。command を足すたびに、その command が実際に探す式を読んで上の条件を見る。あわせて、fact を外した版を比べる版として残し、遅すぎない範囲で全 command の答えが一致することを確かめる。command、前提の pred、枠の順を読む所を変えたら、両方をやり直す。

## 例を探す run は、主張に要らない sig を絞る

`expect 1` の run は、主張に要らない sig を 0 や小さい数に絞ってよい。見つかった例は、範囲を広げても例のままだからである。UNSAT を期待する command の範囲は下げない。

## ソルバーを測って選ぶ

ソルバーは SAT か UNSAT かを変えない。同梱のソルバーでも、重い UNSAT では並列版（Plingeling を 1 スレッドで）が速く、別の command では Glucose が速いことがある。複数のソルバーを同時に走らせて早い方を使う形は、コアが少ないと全体を遅くする。どれも、そのモデル、その機械、その版での結果なので、モデルを変えたら測り直す。
