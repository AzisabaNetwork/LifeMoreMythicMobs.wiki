# Description
指定した座標に持続的な空間を作成します．範囲内への進入，滞在，および退出（または消失）のタイミングで個別にスキルを実行可能です．

# Attributes
| Attribute | Aliases | Description | Default |
|:-----------|:--------|:------------|:--------|
| onEnter    | oEn      | 範囲内に入った瞬間に実行するスキル | (なし)   |
| onStay     | oSt      | 範囲内にいる間，一定間隔で実行するスキル | (なし)   |
| onLeave    | ol      | 範囲外に出た際，または効果終了時に実行 | (なし)   |
| onStart    | oS      | 発動で発火              |    (なし)     |
| onEnd      | oE      | 持続時間が終了した時に発動するスキル名 | (なし)       |
| onTick     | oT      | 一定の間隔で特定のスキルを繰り返し実行する | (なし)       |
| radius     | r       | 空間の半径 | 5.0     |
| duration   | d       | 空間の持続時間（Tick） | 100     |
| interval   | i       | `onStay` 実行および判定の間隔（Tick） | 20      |

# Examples
範囲内に入った敵に毒を与え，出るとメッセージを表示するエリアを作ります．
```yml
持続エリアサンプル:
  Skills:
  - pZone{r=5;d=200;oe=Gas_Enter;os=Gas_Tick;ol=Gas_Leave} @targetLocation
```
# Aliases
- perZone