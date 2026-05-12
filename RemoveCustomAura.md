# RemoveCustomAura

### Description
lmmmで追加されたAura（`OnDeathAura`, `OnKillAura`, `NullRecovery`, `ModifyAttribute`等）を強制的に解除します。
通常、これらのオーラは持続時間の終了や対象の死亡によって終了しますが、このメカニックを使用することで任意のタイミングでオーラを消去し、`onEnd` スキルなどの終了処理を発生させることができます。

※解除には、オーラ付与時に設定した `auraName` (n) と一致する名前を指定する必要があります。

### Attributes
| Attribute | Aliases | Description | Default |
|:----------|:--------|:-------------|:--------|
| auraName | n, 名前 | 解除したいオーラの識別名 | default |

### Examples
> `SpeedAura` という名前で付与された移動速度バフを強制的に解除します。
```yml
ClearBuffSkill:
  Skills:
    - removecustomaura{n=SpeedAura} @self
```

# Aliases
- removeCAura