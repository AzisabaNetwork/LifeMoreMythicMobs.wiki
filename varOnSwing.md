# Description
ターゲットしたプレイヤーに、左クリックに反応するオーラを指定時間付与します。
オーラ持続中にプレイヤーがスイングを行うたびに、指定したスキルが発動します。
ターゲットがプレイヤー以外の場合は何も実行されません。また、同じ識別名（`auraName`）のオーラを再度付与した場合は持続時間のみがリフレッシュ（上書き）されます。

# Attributes
| Attribute  | Aliases      | Description | Default |
|:-----------|:-------------|:-------------|:--------|
| auraName   | n            | オーラの内部的な識別名。 | swing_aura |
| onInteract | oi, skill, s | アクション時に発動するスキル名。 | (空)    |
| duration   | d            | オーラの持続時間 (Tick)。 | 200     |

# Examples
> ターゲットプレイヤーに10秒間（200Tick）のオーラを付与し、期間中にクリックアクションを行うたびに「AttackSkill」を発動させます。
```yml
ClickReactionSkill:
  Skills:
    - varonswing{n=custom_click_aura;s=AttackSkill;d=200} @Target
```

# Aliases
- vOnSwing
