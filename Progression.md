# レベル・転生・スキルツリー

## レベルと経験値

プレイヤーレベルは1～100です。Minecraft標準のレベル・経験値バー・経験値オーブとは同期せず、CCS独自EXPだけでレベルアップします。独自EXPは、`mobs.yml`または`bosses.yml`で有効にしたMobを倒したプレイヤーへ直接加算されます。

```yaml
player:
  max-level: 100
  minecraft-health-scale: 20
  minecraft-max-health: 1024
  hp:
    start: 20
    end: 3000
  atk:
    start: 2
    end: 200
  def:
    start: 0
    end: 100
  required-exp:
    mode: QUADRATIC
    base: 100
    growth: 25
```

必要EXPの`mode`は`QUADRATIC`（`base + growth × (Lv-1)^2`）、`LINEAR`、`FIXED`、`TABLE`から選べます。`TABLE`では`required-exp.values.<level>`を指定します。レベルアップ時は`messages.yml`の`level-up`を使い、`<old_level>`、`<level>`、`<hp_gain>`、`<atk_gain>`、`<def_gain>`を表示できます。

Mob討伐時の設定例:

```yaml
custom-exp: 25
drop-custom-exp: true
```

獲得通知は`messages.yml`の`exp-gained`で編集でき、`<amount>`、`<current>`、`<required>`を利用できます。

CCS上の最大HPは1024を超えて増加できます。`minecraft-max-health`はMinecraft内部に設定する実HP上限であり、CCSの現在HPと最大HPはその範囲へ比例変換されます。HUD、Placeholder、ダメージ、回復、保存には変換前のCCS仮想HPを使用します。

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
