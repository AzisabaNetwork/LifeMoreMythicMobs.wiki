# Description
指定した複数のスキルリストの中から、設定された確率に基づいてランダムに1つのスキルを選択して発動させます。
各スキルの確率は合計値から相対的に計算されるため、全体の合計を100に合わせる必要はありません。選ばれたスキルには元のスキルのターゲット情報がそのまま引き継がれます。

# Attributes
| Attribute | Aliases | Description | Default |
|:----------|:--------|:-------------|:--------|
| skills    | s       | 抽選するスキルと重みのリスト。`スキル名:確率`の形式でカンマ区切りで指定します。重みの値はプレースホルダーに対応しています。 | (空)    |

# Examples
> ターゲットに対して、SkillA（確率10%）、SkillB（確率20%）、SkillC（確率70%）の中から1つをランダムに発動します。
```yml
RandomAttackSkill:
  Skills:
    - newrandomskill{s=SkillA:0.1,SkillB:0.2,SkillC:0.7} @Target
```

# Aliases
- nRandomSkill