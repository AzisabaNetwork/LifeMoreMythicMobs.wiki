# Description
球状範囲をターゲットします

## Attributes
| Attribute | Aliases | Description | Default |
| :-- | :-- | :-- | :-- |
| radius | r | 半径 | 5.00 |
| points | pts, p | 球を形成する点の数 | 32 |
| random | rng | ランダムな位置に点を置くか | false |

## Examples
パーティクルを球状に設置します
```yml
 Skills:
 - e:p{p=flame} @Sphere{r=4.5;pts=100;rng=true}
```