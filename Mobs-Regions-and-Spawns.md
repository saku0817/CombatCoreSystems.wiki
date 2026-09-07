# Mob・Boss・リージョン・スポーン

## Mob定義

```yaml
mobs:
  fire_slime:
    entity-type: SLIME
    name: "<red>炎スライム"
    level:
      min: 5
      max: 12
    stats:
      hp:
        min: 120
        max: 360
      atk:
        min: 12
        max: 35
      def:
        min: 3
        max: 10
    native-attribute: FIRE
    immunity:
      - FIRE
    resistance:
      WATER: -0.20
    custom-exp: 45
    drop-custom-exp: true
    show-level: true
```

`custom-exp`はMinecraft経験値ではなくCCS独自EXPです。`drop-custom-exp: false`にすると、そのMobを倒しても独自EXPを加算しません。旧`exp`キーも読み込み互換があります。

## バニラMobの編集

`mobs.yml`の`vanilla-mobs`では、自然湧き・スポナー・コマンド等で生成されたバニラMobを独自Mobと同様に編集できます。

```yaml
vanilla-mobs:
  zombie:
    name: "<green>ゾンビ</green>"
    entity-type: ZOMBIE
    level: {min: 1, max: 5}
    stats:
      hp: {min: 20, max: 40}
      atk: {min: 3, max: 6}
      def: {min: 0, max: 0}
    native-attribute: PHYSICAL
    immunity: []
    resistance: {}
    custom-exp: 10
    drop-custom-exp: true
    show-level: true
```

未登録のバニラMobはCCS計算上のDEFを0として扱い、Minecraft標準Armorによる軽減を二重適用しません。登録したバニラMobは`stats.def`を明示的に設定できます。同じ`entity-type`は1つだけ定義してください。

Bossも同様の基礎項目を持ち、フェーズ移行時に `BossPhaseChangeEvent` が発火します。

## リージョン作成

```text
/ccsadmin region wand
/ccsadmin region pos1
/ccsadmin region pos2
/ccsadmin region create fire_field
/ccsadmin region info fire_field
```

木の斧が初期選択ツールです。定義はワールド、2座標、全高度指定、フラグから構成されます。

```yaml
regions:
  fire_field:
    world: world
    pos1: {x: 0, y: 60, z: 0}
    pos2: {x: 100, y: 100, z: 100}
    full-height: false
    flags:
      pvp: true
```

## スポーン定義

```yaml
spawns:
  fire_slime_field:
    enabled: true
    region: fire_field
    max-alive: 20
    amount: 3
    definition: fire_slime
    boss: false
    interval-seconds: 30
    player-range: 48
    despawn-seconds: 120
```

安全な地点を最大12回探索し、最大同時数とプレイヤー距離を確認して生成します。通常Mobは戦闘中でなく、周囲にプレイヤーがいない状態が続くと削除対象になります。

手動生成:

```text
/ccsadmin spawn mob 100 65 200 fire_slime
/ccsadmin spawn boss 100 65 200 flame_lord
```
