# 武器・スキル・装備

## 武器

武器レベルは1～100、レアリティは1～5です。近接と遠距離を分け、通常攻撃に加えてスキル・必殺技、装備可能レベル、属性補正、最大5段階の限界突破を定義できます。

```yaml
weapons:
  flame_blade:
    material: DIAMOND_SWORD
    category: MELEE
    rarity: 4
    base-atk:
      level-1: 18
      level-100: 420
    attribute-bonus:
      type: FIRE_DAMAGE
      value: 0.15
    equip-level:
      min: 20
      max: 100
    custom-model-data: 1001
    lore:
      - "<gray>炎を帯びた長剣"
    skill:
      id: flame_slash
      name: "<red>炎斬"
      multiplier: 1.8
      attribute: FIRE
      cooldown: 8
      charges: 1
      radius: 3
      target: ENEMY
    ultimate:
      id: inferno
      name: "<gold>獄炎"
      multiplier: 4.0
      attribute: FIRE
      cooldown: 45
      charges: 1
      radius: 6
      target: AREA
    limit-breaks:
      1:
        atk-percent: 0.05
```

武器経験値は初期設定では二次式（base 100、growth 25）です。

## バニラ武器のATK変換

バニラ武器をメインハンドに持つと、`levels.yml`の設定値がCCS武器ATKとしてプレイヤー基礎ATKへ加算されます。独自武器にはこの変換を重複適用しません。

```yaml
player:
  vanilla-weapons:
    enabled: true
    conversion-multiplier: 1.0
    attack-values:
      IRON_SWORD: 6.0
      DIAMOND_SWORD: 7.0
      NETHERITE_AXE: 10.0
      BOW: 6.0
      CROSSBOW: 9.0
```

計算は`変換ATK = attack-values.<MATERIAL> × conversion-multiplier`、最終ATKは`(レベル基礎ATK + 独自武器ATKまたは変換ATK) × (1 + ATK_PERCENT) + ATK_FLAT`です。

## 装備

装備レアリティは3～5、最大レベルは9／12／15です。スロットは `HEAD`、`CHEST`、`LEGS`、`FEET`、`RESONANCE`、`DIVINE_HEART`、および武器用の `MELEE_WEAPON`、`RANGED_WEAPON` です。

```yaml
equipment:
  guardian_helm:
    material: DIAMOND_HELMET
    slot: HEAD
    rarity: 4
    max-level: 12
    main-stat:
      type: DEF_FLAT
      level-1: 12
      max-level: 85
    substats:
      - type: HP_PERCENT
        value: 0.08
      - type: CRIT_RATE
        value: 0.04
    set: guardian
    lore:
      - "<gray>守護者セット"
```

## セット効果

```yaml
sets:
  guardian:
    two-piece:
      modifiers:
        DEF_PERCENT: 0.15
    four-piece:
      modifiers:
        HP_PERCENT: 0.20
        HEALING_POWER: 0.10
```

2部位・4部位の修正値を別々に定義します。

## 神の心

```yaml
divine-hearts:
  flame_heart:
    modifiers:
      FIRE_DAMAGE: 0.20
    normal-attack-attribute: FIRE
    skill:
      attribute: FIRE
      multiplier: 1.15
      radius-add: 1.0
    ultimate:
      attribute: FIRE
      multiplier: 1.25
      radius-add: 2.0
```

通常攻撃の属性変換と、スキル／必殺技の属性・倍率・範囲補正を設定できます。
