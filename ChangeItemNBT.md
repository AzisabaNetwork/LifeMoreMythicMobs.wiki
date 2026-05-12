# ChangeItemNBT

### Description
ターゲット（プレイヤー）がメインハンドに持っているアイテムの NBT タグを直接書き換えます。
独自のメタデータをアイテムに付与することができ、他のプラグインとの連携や、特定のアイテム判定用フラグの作成に利用できます。

※このメカニックは String（文字列）形式で NBT を保存します。
※アイテムを持っていない場合や、ターゲットがプレイヤー以外の場合は動作しません。

### Attributes
| Attribute | Aliases | Description | Default |
|:----------|:--------|:-------------|:--------|
| tag | t | 書き換える NBT のキー名（タグ名） | DefaultTag |
| val | v | 設定する NBT の値（文字列） | 0 |

### Examples
> 現在持っているアイテムに `IsSoulbound` というタグで `true` という値を書き込みます。
```yml
SoulboundSkill:
  Skills:
    - changeitemnbt{t=IsSoulbound;v=true} @self