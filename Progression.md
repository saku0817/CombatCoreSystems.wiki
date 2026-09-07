# レベル・転生・スキルツリー

## レベルと経験値

プレイヤーレベルは1～100です。Minecraft標準経験値の獲得を検出し、初期設定では5倍してCCS経験値へ変換します。必要経験値と基礎ステータスは `levels.yml` で管理します。

```yaml
player:
  max-level: 100
  vanilla-exp-multiplier: 5
  hp:
    level-1: 20
    level-100: 3000
  atk:
    level-1: 2
    level-100: 200
  def:
    level-1: 0
    level-100: 100
```

## 転生

レベル100で転生できます。レベルと経験値をリセットし、初期設定では転生1回につきHP +100、ATK +20、DEF +10の永続ボーナスを得ます。GUIは `/ccs open rebirth` です。

## スキルツリー

プリセットを5個保持できます。プリセット変更とリセットにはそれぞれ24時間のクールダウンがあります。

```yaml
trees:
  warrior:
    nodes:
      power_1:
        max-rank: 3
        ranks:
          1:
            cost: 1
            modifiers:
              ATK_PERCENT: 0.03
          2:
            cost: 1
            modifiers:
              ATK_PERCENT: 0.06
          3:
            cost: 2
            modifiers:
              ATK_PERCENT: 0.10
        requirements:
          level: 10
          rebirth: 0
          nodes: {}
        exclusive-group: offense_path
```

`requirements.nodes` には前提ノードと必要ランクを指定します。同じ `exclusive-group` の排他条件を使って分岐を作れます。編集GUIは `/ccs open skilltree` です。
