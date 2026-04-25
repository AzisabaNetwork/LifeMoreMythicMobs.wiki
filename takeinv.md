# Description
プレイヤーのインベントリから，指定されたMMIDのアイテムを特定の個数削除します．

## Attributes
| Attribute | Aliases | Description | Default |
| :-- | :-- | :-- | :-- |
| item | i, material, m | 削除したいアイテムのmmid | "null" |
| amount | a | 削除したいアイテムの個数 | 1 |

## Examples
10個の`vote_ticket`をインベントリから削除します．
```yml
 Skills:
 - takeinv{m=vote_ticket;a=10}
```