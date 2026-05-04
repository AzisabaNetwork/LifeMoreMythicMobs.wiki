# Description
ターゲットしたプレイヤーに、右クリック(Use)に反応するオーラを指定時間付与します。
オーラ持続中にプレイヤーがアイテムを持って右クリックを行うたびに、指定したスキルが発動します。
ターゲットがプレイヤー以外の場合は何も実行されません。また、同じ識別名（`auraName`）のオーラを再度付与した場合は持続時間のみがリフレッシュ（上書き）されます。

# Attributes
| Attribute  | Aliases      | Description | Default |
|:-----------|:-------------|:-------------|:--------|
| auraName   | n            | オーラの内部的な識別名。 | use_aura |
| onInteract | oi, skill, s | アクション時に発動するスキル名。 | (空)    |
| duration   | d            | オーラの持続時間 (Tick)。 | 200     |

# Examples
> ターゲットプレイヤーに10秒間（200Tick）のオーラを付与し、期間中にクリックアクションを行うたびに「AttackSkill」を発動させます。
```yml
ClickReactionSkill:
  Skills:
    - varonuse{n=custom_click_aura;s=AttackSkill;d=200} @Target
```

# Aliases
- vOnUse
