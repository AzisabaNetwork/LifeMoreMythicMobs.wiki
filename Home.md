LifeMoreMythicMobsのWikiです．

このプラグインで追加されたスキル群の説明をまとめています．

確認したい機能をクリックすることで，詳細な説明を確認することができます．

**ショートカット**
- [Mechanics](#mechanics)
- [Meta Mechanics](#meta-mechanics)
- [Conditions](#conditions)
- [Targeters](#targeters)
- [Placeholders](#placeholders)

# ページ一覧

## Mechanics
具体的なMechanicの記述法は[MythicMobs Wiki](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/Mechanics)を参照してください。

| Mechanic | Description |
|:---|:---|
| [takeinv](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/takeinv) | インベントリからアイテムを削除します。 |
| [particleVerticalRing](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/particleverticalring) | `particleRing` の向きが垂直方向になったバージョンです。 |
| bossbar | ボスバーを表示します。（非推奨） |
| removebossbar | `bossbar` で作成したバーを削除します。 |
| modifybossbar | `bossbar` で作成したバーの設定を変更します。 |
| [nullRecovery](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/nullRecovery) | ヒール量を指定した値の分だけ低下させます。 |
| [slotJam](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/slotJam) | プレイヤーのホットバースロットを固定（ロック）します。 |
| [fakeSoundDistortion](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/fakeSoundDistortion) | 指定したサウンドのピッチを動的に変化させて再生します。 |
| [setFirstPersonView](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/setFirstPersonView) | プレイヤーの視点を指定した座標へ強制的に移動させます。 |
| [fakeWorldBorder](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/fakeWorldBorder) | プレイヤーに対して仮想のワールドボーダーを表示します。 |
| [skyRotation](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/skyRotation) | 空の回転（時間経過）を高速で変化させます。 |
| [fakeBlock](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/fakeBlock) | 詠唱者の視界にのみ、指定座標のブロックを別の種類として一時的に表示させます。 |
| [lockInventory](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/lockInventory) | ターゲットのインベントリの特定スロットをロックし、アイテムの移動を無効化します。 |
| [modifyPlayerAttribute](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/modifyPlayerAttribute) | ターゲットの特定の属性（Attribute）を指定時間だけ一時的に変更します。 |
| [ShapeRenderer](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/ShapeRenderer) | 数式や形状に基づいてパーティクルを瞬時に描画します。 |
| [BouncingRaytrace](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/BouncingRaytrace) | ブロックに当たると反射し，エンティティに当たるとスキルを発動するレイキャストを射出します． |
| [PersistentZone](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/PersistentZone) | 指定座標に持続的な空間を作成し，進入・滞在・退出のタイミングでスキルを実行します． |
| [TypeBuff](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/TypeBuff) | 対象に与え、tDamageで与える属性のバフ・デバフを行います |
| [TypeOffensiveBuff](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/TypeOffensiveBuff) | 自分に与え、tDamageで与える属性のバフ・デバフを行います |
| [TypeDamage](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/TypeDamage) | tBuffの効果を適用したい場合に使うdamageメカニックです |

## Meta Mechanics
特別な高度な機能を持ち、主に他のスキルを呼び出したり、変数を操作したりするために使用されます。

| Mechanic | Description |
|:---|:---|
| [MMLuckEval](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/MMLuckEval) | 独自のスクリプトエンジンで計算を行い、その結果をMythicMobsの変数に代入します。 |
| [SetVarDisplayName](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/SetVarDisplayName) | アイテムの表示名（Display Name）を取得して変数に格納します。 |
| [SetVarLoreLine](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/SetVarLoreLine) | アイテムの説明文（Lore）の特定の行を取得して変数に格納します。 |
| [VarSubstring](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/VarSubstring) | 変数内の文字列から指定した範囲を抽出します。 |
| [VarExtractNumber](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/VarExtractNumber) | 変数内の文字列から数値部分のみを抽出します。 |
| [VarReplaceRegex](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/VarReplaceRegex) | 正規表現に基づいて変数内の文字列を置換します。 |
| [newRandomSkill](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/newRandomSkill) | 設定された重みに基づいて、リストからランダムに1つのスキルを発動させます。 |
| [onDeathAura](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/onDeathAura) | ターゲットに監視用オーラを付与し、死亡時または時間切れ時に指定スキルを発動させます。 |
| [onKillAura](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/onKillAura) | ターゲットに監視用オーラを付与し、キル時または時間切れ時に指定スキルを発動させます。 |
| [varOnSwing](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/varOnSwing) | Swingに反応して指定スキルを発動するオーラを付与します。 |
| [varOnUse](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/varOnUse) | Useに反応して指定スキルを発動するオーラを付与します。 |
| [RemoveCustomAura](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/RemoveCustomAura) | lmmmで追加されたオーラを解除します |
| [ChangeItemNBT](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/ChangeItemNBT) | ItemにNBTタグを追加します |
| [GetItemNBT](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/GetItemNBT) | ItemのNBTタグを取得します |
| [DispatchVariableSkill](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/DispatchVariableSkill) | 変数の値によって実行するスキルを動的に切り替えます． |
| [CallWithArgs](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/callWithArgs) | 指定したスキルに対して，引数を変数として渡しながら実行します． |
| [VariableCast](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/VariableCast) | 指定した変数の値を、指定した数値型にキャストします． |

## Conditions
具体的なConditionの記述法は[MythicMobs Wiki](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/conditions)を参照してください。

| Condition | Type | Description |
|:---|:---|:---|
| [CompareValues](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/CompareValues) | Meta | 指定された2つの値を比較します。 |
| [ItemInSlot](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/ItemInSlot) | Entity | 指定スロットに特定のmmidアイテムがあるか確認します。 |
| [PlayersInRadius](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/PlayerInRadius) | Entity | 範囲内にいるプレイヤーの人数を判定します。 |
| [isPet](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/isPet) | Entity | MyPetによって召喚されたペットかどうかを判定します。 |
| [HasEmptyInventorySlot](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/HasEmptyInventorySlot) | Entity | インベントリに空きスロットがあるか確認します。 |
| [BowTension](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/BowTension) | Meta | 弓を引き絞っている強さ（テンション）を確認します。 |
| [mmidContains](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/mmidContains) | Meta | アイテムのmmidに特定の文字列が含まれているか判定します。 |
| [mmidStartsWith](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/mmidStartsWith) | Meta | アイテムのmmidが特定の文字列から始まっているか判定します。 |
| [serverEquals](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/serverEquals) | Meta | 現在実行されているサーバー名が一致するか確認します。 |
| [varNotEquals](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/varNotEquals) | Meta | 指定した変数の値が一致「しない」ことを確認します。 |
| [DayOfWeek](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/DayOfWeek) | Meta | 現在の曜日を確認します。 |
| [realtime](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/realtime) | Meta | 現実世界の時刻を確認します。 |

## Targeters
具体的なTargeterの記述法は[MythicMobs Wiki](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/Targeters)を参照してください。

| Targeter | Type | Description |
|:---|:---|:---|
| @[Sphere](https://github.com/AzisabaNetwork/LifeMoreMythicMobs/wiki/Sphere) | Multi-Location | 球状範囲をターゲットします |

## Placeholders
具体的なPlaceholderの記述法は[MythicMobs Wiki](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/Placeholders)を参照してください。

| Placeholder | Function |
|:---|:---|
| `<caster.armor>` | キャスターの防御力値を返します。 |
| `<caster.attack>` | キャスターの攻撃力値を返します。 |
| `<caster.luck>` | キャスターの幸運値を返します。 |
| `<caster.mainhand.tag>` | メインハンドアイテムの `CustomModelData` 値を返します。 |
| `<caster.offhand.tag>` | オフハンドアイテムの `CustomModelData` 値を返します。 |
| `<caster.mmid>` | メインハンドアイテムのMythicMobs ID（mmid）を返します。 |
| `<server-name>` | 実行されているサーバーの名前を返します。 |