# Description
詠唱者（スキルを発動したプレイヤー）の視界にのみ、指定した座標のブロックを別の種類として表示させます。設定した時間が経過すると、実際のブロックの表示へと戻ります。
この効果はクライアントサイドでのみ処理されるため、他のプレイヤーやサーバー上の実際のブロックデータには影響を与えません。

# Attributes
| Attribute | Aliases | Description | Default |
|:----------|:--------|:-------------|:--------|
| material  | m       | 表示させるブロックの種類（Material名） | STONE   |
| duration  | d       | 偽のブロックを表示し続ける時間 (Tick) | 100     |

# Examples
> ターゲットした座標のブロックを、10秒間（200Tick）だけダイヤモンドブロックとして表示させます。
```yml
FakeDiamondSkill:
  Skills:
    - fakeblock{m=DIAMOND_BLOCK;d=200} @TargetLocation