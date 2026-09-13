# 武器・スキル・装備

v1.4.0ではスキルは **手持ち武器のドロップ操作**（実際には落とさない）、必殺技は **しゃがみ＋攻撃**（通常攻撃をキャンセル）です。コマンドも併用可能です。天賦・説明文・複合式・落日を含む実装例と全追加キーは [v1.4.0ガイド](v1.4.0) を参照してください。

装備レベルはプレイヤーの独自レベル条件です。下記例の武器はLv.20未満では攻撃力加算・スキルが無効です。`attribute-bonus.type`は`FIRE`を推奨し、旧例の`FIRE_DAMAGE`もv1.3.1から互換読込します。

## 武器

武器レベルは1～100、レアリティは1～5です。近接と遠距離を分け、通常攻撃に加えてスキル・必殺技、装備可能レベル、属性補正、最大5段階の限界突破を定義できます。

```yaml
weapons:
  flame_blade:
    material: DIAMOND_SWORD
    type: MELEE
    rarity: 4
    base-atk:
      level-1: 18
      level-100: 420
    attribute-bonus:
      type: FIRE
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
      cooldown-seconds: 8
      charges: 1
      radius: 3
      target: ENEMY
    ultimate:
      id: inferno
      name: "<gold>獄炎"
      multiplier: 4.0
      attribute: FIRE
      cooldown-seconds: 45
      charges: 1
      radius: 6
      target: AREA
    limit-breaks:
      1:
        skill.multiplier: 2.0
```

武器経験値は初期設定では二次式（base 100、growth 25）です。

`category`または`type`は`MELEE`（近接）、`RANGED`（遠距離）、`UNCATEGORIZED`（未指定）です。両方ある場合はtype優先。バニラ武器には通常、種別を設定しません。

## ホットバー武器と自動監査

メイン武器の手動登録はv1.2.1で廃止。v1.4.0からは利き手とオフハンドの有効CCS武器ATK・属性ボーナスを加算し、ホットバーにあるだけでは加算しません。UNCATEGORIZEDは所持数監査から除外します。

ホットバーとオフハンドは、近距離・遠距離の種別ごとに最大1本です。同じ種別が2本以上ある場合は、最後に実際に使用した個体を残します。一度も使用していない場合はランダムに1本を残します。余分な武器はインベントリスロット9～35へ移動し、空きがなければプレイヤー位置へドロップします。クリック、ドラッグ、持替え、オフハンド交換、拾得、ドロップ、武器使用後に監査します。

## 新強化GUI

`/ccs`の強化画面は次の4カテゴリです。

| カテゴリ | 操作 |
|---|---|
| プレイヤーレベルアップ | 3等級のPLAYER素材数を選択して独自EXPを加算 |
| 武器レベルアップ＆限界突破 | インベントリ内の武器を選び、素材強化または同一武器消費で限界突破 |
| 装備レベルアップ | インベントリ内・装備中の装備を選んで強化 |
| 変換 | 実物と数値素材の相互変換、上級・下級の10:1変換 |

強化詳細では各素材の上の「1個増やす」、下の「1個減らす」を通常クリック・タップします。強化前レベル/EXP、強化後レベル/EXP、上昇幅を確認してから確定できます。

変換画面で素材を選ぶと、実物→数値、数値→実物、上級へ、下級への4ボタンを表示します。等級変換は数値素材を10:1で交換します。数値素材はプレイヤーデータへ永続保存されます。

スキルは`/ccs skill`、必殺技は`/ccs ultimate`を手持ちCCS武器で実行します。装備は`/ccs open equipments`から選択でき、装備中のアイコンをタップすると解除できます。Java／Bedrock共通の操作です。[詳細](v1.3.0)を参照してください。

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

計算は`変換ATK = attack-values.<MATERIAL> × conversion-multiplier`、最終ATKは`(レベル基礎ATK + ホットバー内CCS武器ATK合計 + メインハンドのバニラ変換ATK) × (1 + ATK_PERCENT) + ATK_FLAT`です。

## 装備

装備レアリティは3～5、最大レベルは9／12／15です。使用する装備スロットは `HEAD`、`CHEST`、`LEGS`、`FEET`、`RESONANCE`、`DIVINE_HEART`です。旧データの`MELEE_WEAPON`、`RANGED_WEAPON`登録は読み込み時に削除されます。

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
      - HP_PERCENT
      - CRIT_RATE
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
    rules:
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
