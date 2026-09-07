# 設定リファレンス

設定は `plugins/CombatCoreSystems/` に生成されます。文字列はMiniMessage形式を利用できます。編集後は `/ccsadmin reload` を実行してください。

## ファイル一覧

| ファイル | 内容 |
|---|---|
| `config.yml` | 全体、戦闘時間、HUD、表示、性能上限、色 |
| `messages.yml` | メッセージ |
| `storage.yml` | 保存方式と接続 |
| `levels.yml` | レベル、経験値、転生、強化素材 |
| `reactions.yml` | 元素反応 |
| `buffs.yml` | バフ／デバフ |
| `sets.yml` | セット効果 |
| `gui.yml` | GUIとHUD |
| `weapons.yml` | 武器、スキル、必殺技 |
| `equipment.yml` | 防具・装備 |
| `divine_hearts.yml` | 神の心 |
| `skill_trees.yml` | スキルツリー |
| `mobs.yml` / `bosses.yml` | Mob／Boss |
| `regions.yml` / `spawns.yml` | 領域と自動生成 |
| `encyclopedia.yml` | 図鑑カテゴリ |

## config.ymlの主要項目

```yaml
data-version: 1
server-name: "<gold>CombatCoreSystems</gold>"
pvp-enabled: true
combat-duration-seconds: 10
element-attachment-seconds: 5
autosave-minutes: 20
backup-hours: 12
backup-retention: 7

text-display:
  enabled: true
  duration: 0.8
  max-per-player: 20

hud:
  sidebar: true
  actionbar: true
  update-ticks: 5

region-wand:
  material: WOODEN_AXE

performance:
  max-operations-per-tick: 250
```

## バフ例

```yaml
buffs:
  battle_focus:
    kind: BUFF
    target: SELF
    duration: 10
    permanent: false
    max-stacks: 3
    reapply: REFRESH
    modifiers:
      flat:
        ATK_FLAT: 10
      percent:
        CRIT_RATE: 0.05
  regeneration:
    kind: BUFF
    target: SELF
    duration: 8
    permanent: false
    max-stacks: 1
    reapply: REFRESH
    tick-effect:
      healing: true
      fixed: 5
      multiplier: 0.02
      interval: 20
      critical: false
  burning:
    kind: DEBUFF
    target: ENEMY
    duration: 6
    permanent: false
    max-stacks: 1
    reapply: REFRESH
    tick-effect:
      healing: false
      fixed: 3
      multiplier: 0.10
      element: FIRE
      interval: 20
      critical: false
```

`interval` はtick単位です（20 ticks = 約1秒）。

## 使用できる主なステータスキー

- 基礎: `HP_FLAT`、`HP_PERCENT`、`ATK_FLAT`、`ATK_PERCENT`、`DEF_FLAT`、`DEF_PERCENT`
- 上級: `CRIT_RATE`、`CRIT_DAMAGE`、`HEALING_POWER`、`COOLDOWN`、`ATTACK_SPEED`
- 属性: `FIRE_DAMAGE`、`WATER_RESISTANCE` のような各属性の `DAMAGE` / `RESISTANCE`
- 貫通・低下: `DEF_DOWN`、`DEF_IGNORE`、各属性の `RESISTANCE_DOWN` / `RESISTANCE_IGNORE`

## 元素反応例

```yaml
reactions:
  vaporize:
    elements: [FIRE, WATER]
    type: DAMAGE_MULTIPLIER
    multiplier: 1.5
```

実際の全10反応は初回生成される `reactions.yml` を基準に調整してください。

## 安全な再読込

全ファイルの構文と参照を先に検証し、エラーがあれば適用しません。コンソールに示されたファイル名、定義ID、設定パスを修正してから再度実行してください。
