# Description
指定されたEntityが，MyPetのモブかどうかをチェックします．
# Attributes
| Attribute | Aliases | Description | Default |
| :-- | :-- | :-- | :-- |
| invert | i, 逆転 | trueとfalseの逆転を行うか | false |

# Examples
ターゲットのMobがMyPetのモブの場合，trueを返します．
```yml
 TargetConditions:
 - isPet{}
```
ターゲットのMobがMyPetのモブでない場合，trueを返します．
```yml
 TargetConditions:
 - isPet{i=true}
```