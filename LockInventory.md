# Description
ターゲットしたプレイヤーのインベントリの特定スロットをロックし、アイテムのクリックやドラッグによる移動を一時的に無効化します。
ターゲットがプレイヤー以外（通常のMobなど）の場合は何も実行されません。

# Attributes
| Attribute | Aliases | Description | Default |
|:----------|:--------|:-------------|:--------|
| slots     | s       | ロックするスロット番号 | 0       |
| duration  | d       | ロックを継続する時間 (Tick) | 200     |
| blockswap| bs, swap | オフハンドの切替をブロックするか | true |

# Examples
> ターゲットしたプレイヤーのホットバー（0〜8番スロット）とオフハンド（40番スロット）を、10秒間（200Tick）ロックします。
```yml
LockHotbarSkill:
  Skills:
    - lockinventory{s=0-8,40;d=200} @Target
```

# Aliases
- LockInv