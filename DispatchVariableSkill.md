# Description
指定した変数を，指定された時間（duration）をかけて start から end まで線形に変化させながら，一定間隔で特定のスキルを繰り返し実行（Dispatch）します．

# Attributes
| Attribute  | Aliases | Description | Default                |
|:-----------|:--------|:------------|:-----------------------|
| skill      | s       | 繰り返し実行するスキル名    | (必須)                  |
| variable   | v, var  | 変化させる変数名          | `caster.dispatch_val` |
| duration   | d, dur  | 処理全体の Tick 数       | 20                     |
| start      | st, sv  | 開始時の変数の値          | 0.0                    |
| end        | ed, ev  | 終了時の変数の値          | 1.0                    |
| interval   | i       | スキルを実行する間隔 (Tick) | 1                      |

# Examples
1秒間（20tick）かけて，変数 `caster.power` を 0.0 から 10.0 まで増加させながら，その値に応じたダメージと演出を発生させます．
```yml
Logic_Laser:
  Skills:
    - dispatchVariable{s=Logic_Laser_Tick;st=0;ed=10;d=20;v=caster.power} @self

Logic_Laser_Tick:
  Skills:
    - damage{a="<caster.var.power>"} @target
    - effect:particles{p=end_rod;a="<caster.var.power>*2";v=0.1} @targetLocation