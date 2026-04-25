# Description
スキルが実行された時，現実世界での曜日が指定された曜日を一致するかをチェックします．
# Attributes
| Attribute | Aliases | Description | Default |
| :-- | :-- | :-- | :-- |
| day | d, 曜日 | 曜日名を指定 (英語) | monday |

# Examples
今日が土曜日だった場合，trueを返します．
```yml
 Conditions:
 - DayOfWeek(d=saturday)
```