# Description
ターゲットしたエンティティ（LivingEntity）の特定の属性（Attribute）を、指定した時間だけ一時的に変更します。
同じ識別名（`auraName`）を持つ効果を同じターゲットに再度付与した場合は、効果が重複せずに上書きされます。
ターゲットがLivingEntityではない場合は何も実行されません。

# Attributes
| Attribute | Aliases | Description | Default |
|:----------|:--------|:-------------|:--------|
| amount    | a       | 属性の変更量。プレースホルダーに対応しています。 | 0.0     |
| duration  | d       | 変更を維持する時間 (Tick) | 100     |
| type      | t, attribute | 変更する属性の種類（例: `MAX_HEALTH`, `ATTACK_DAMAGE`）。先頭の`GENERIC_`は省略可能です。 | GENERIC_ARMOR |
| auraName  | n       | 効果の内部的な識別名。 | attr_mod|
| fixed     | f       | `true`の場合、最終的な属性値が`amount`の値と一致するように変更します。`false`の場合は現在の値に加算します。 | false   |

# Examples
> ターゲットの最大体力を10秒間（200Tick）、50増加させます。
```yml
HealthBoostSkill:
  Skills:
    - modifyplayerattribute{t=MAX_HEALTH;a=50;d=200;n=health_boost_buff} @Target
```

# Aliases
- modPAttribute