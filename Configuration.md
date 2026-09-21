# 設定リファレンス

v1.4.5の汎用Trigger・Action・Stack・Field、イベント補正・回復連動・範囲選択の全追加キーは [v1.4.5 YAML差分](ChatGPT-YAML-v1.4.5) を参照してください。弓のチャージ式と互換性は [v1.4.5ガイド](v1.4.5) に記載しています。

v1.4.4の装備抽選候補・セット条件トリガー・モブの図鑑material・GUI追加キーは [GPT用YAML差分](ChatGPT-YAML-v1.4.4) に全追加仕様と実装例を記載しています。

v1.4.3の段階別武器定義・天賦hand・追加表示設定は [v1.4.3ガイド](v1.4.3) を参照してください。ChatGPTによる設定作成には [引き継ぎ書](ChatGPT-YAML-Handoff) と [完全参照](ChatGPT-YAML-Reference) を使用できます。

v1.4.2で追加した全キー、装備・神心の例、設定自動補完とWeb編集は [v1.4.2ガイド](v1.4.2) を参照してください。

v1.4.0の天賦・技・エフェクト・表示の全追加キーと完全な実装例は [v1.4.0ガイド](v1.4.0) を参照してください。

v1.3.1の追加キーと互換読込は [v1.3.1ガイド](v1.3.1) を参照してください。`equipment.yml`・`divine_hearts.yml`の配布ファイルには複数行のコメント例があります。既存の設定ファイルは上書きしません。

設定は `plugins/CombatCoreSystems/` に生成されます。文字列はMiniMessage形式を利用できます。編集後は `/ccsadmin reload` を実行してください。

v1.3.0では配布YAMLをUTF-8・2スペースのブロック形式へ統一しています。既存ファイルは保持されます。追加設定キーと完全な武器例は[v1.3.0ガイド](v1.3.0#追加設定キー)に掲載しています。スキルCTは`cooldown-seconds`を推奨し、旧`cooldown`も読み込みます。

## ファイル一覧

| ファイル | 内容 |
|---|---|
| `config.yml` | 全体、戦闘時間、HUD、表示、性能上限、色 |
| `messages.yml` | メッセージ |
| `storage.yml` | 保存方式と接続 |
| `levels.yml` | レベル、経験値、転生、強化素材 |
| `reactions.yml` | 属性反応 |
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
attribute-attachment-seconds: 5
autosave-minutes: 20
backup-hours: 12
backup-retention: 7
damage:
  global-multiplier: 2.0

text-display:
  enabled: true
  show-overdamage: true
  duration-seconds: 0.8
  max-per-player: 20

hud:
  sidebar-enabled: true
  actionbar-enabled: true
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
      attribute: FIRE
      interval: 20
      critical: false
```

`interval` はtick単位です（20 ticks = 約1秒）。

## 使用できる主なステータスキー

- 基礎: `HP_FLAT`、`HP_PERCENT`、`ATK_FLAT`、`ATK_PERCENT`、`DEF_FLAT`、`DEF_PERCENT`
- 上級: `CRIT_RATE`、`CRIT_DAMAGE`、`HEALING_POWER`、`COOLDOWN`、`ATTACK_SPEED`
- 属性: `FIRE_DAMAGE`、`WATER_RESISTANCE` のような各属性の `DAMAGE` / `RESISTANCE`
- 低下: `DEF_DOWN`、各属性の `RESISTANCE_DOWN`
- 貫通は実装していません。`DEF_IGNORE` と各属性の `RESISTANCE_IGNORE` は無効なキーです。

## 属性反応例

```yaml
reactions:
  vaporize:
    name: "蒸発"
    attributes: [FIRE, WATER]
    radius: 0.0
    cooldown: 2.0
    damage-components:
      FIRE: 0.5
      WATER: 0.5
```

`reactions.yml` の全キーは `name`、`attributes`、`radius`、`cooldown`、`hits`、`multi-hit-attribute`、`levitation`、`damage-components`、`resistance-down.attribute`、`resistance-down.amount`、`resistance-down.duration` です。`hits` は `multi-hit-attribute` の成分だけに適用します。

## 全設定キー

すべての設定ファイルに共通して `data-version` を先頭に置きます。定義ファイルはIDをキーにした可変長マップです。

- `config.yml`: `server-name`、`pvp-enabled`、`combat-duration-seconds`、`attribute-attachment-seconds`、`autosave-minutes`、`backup-hours`、`backup-retention`、`damage.global-multiplier`、`text-display.enabled`、`.show-overdamage`、`.duration-seconds`、`.max-per-player`、`hud.sidebar-enabled`、`.actionbar-enabled`、`.update-ticks`、`region-wand.material`、`performance.max-operations-per-tick`、`attribute-colors.<FIRE|WATER|WIND|THUNDER|MOON>`、`rarity-colors.<1..5>`
- `messages.yml`: `prefix`、`exp-gained`、`level-up`、`weapon-audit-moved`、`damage-display.normal|critical|reaction|overdamage|heal`と、表示文を管理する各メッセージキー。本文では`<player>`、`<amount>`、`<current>`、`<required>`、`<old_level>`、`<level>`、`<hp_gain>`、`<atk_gain>`、`<def_gain>`、`<damage>`、`<overdamage>`、`<reaction>`、`<heal>`などを使えます。
- `gui.yml`: `main-menu.title`、`.size`、`.entries.<id>.slot|icon|name`、`enhancement.title`、`.player.name|lore`、`.weapon.name|lore`、`.equipment.name|lore`、`.conversion.name|lore`、`.weapon-list-title`、`.equipment-list-title`、`.detail-title`、`.conversion-title`、`.preview-name|before|after|gain`、`.player-target`、`.material-count|exp|controls`、`.limit-break|limit-break-lore|limit-break-success`、`.confirm|success|failure|conversion-failed`、`.conversion-count|conversion-controls|tier-controls`、`hud.sidebar-title`、`.sidebar-lines`、`.combat-actionbar`、`.attribute-actionbar`
- `levels.yml`: `player.max-level`、`.minecraft-health-scale`、`.minecraft-max-health`、`.hp.start|end`、`.atk.start|end`、`.def.start|end`、`.required-exp.mode|base|growth|values.<level>`、`.vanilla-weapons.enabled|conversion-multiplier|attack-values.<MATERIAL>`、`.rebirth.hp|atk|def`、`weapon-exp.mode|base|growth`、`equipment-exp.mode|base|growth`、`materials.<id>.name|material|exp|type|custom-model-data|lore`
- `storage.yml`: `backend`、`sqlite.file`、`mysql.host|port|database|username|password|use-ssl`
- `weapons.yml`: `weapons.<id>.name|material|type|rarity|base-atk.level-1|level-100|attribute-bonus.type|value|equip-level.min|max|custom-model-data|lore|skill.*|ultimate.*|limit-breaks.*`（`type`は`MELEE|RANGED`、旧`category`も互換読込）
- `equipment.yml`: `equipment.<id>.name|material|slot|rarity|max-level|main-stat.type|level-1|max-level|substats|set|custom-model-data|lore`
- `mobs.yml` / `bosses.yml`: `mobs.<id>`、`vanilla-mobs.<id>`、`bosses.<id>`の各定義で`name|entity-type|level.min|max|stats.hp.min|max|stats.atk.min|max|stats.def.min|max|native-attribute|immunity|resistance.<ATTRIBUTE>|custom-exp|drop-custom-exp|show-level|drops.<id>.item|amount|chance|skills.<id>.*`を指定します。旧`exp`も互換読込します。
- `buffs.yml`: `buffs.<id>.kind|target|duration|permanent|max-stacks|reapply|modifiers.flat|percent|tick-effect.healing|fixed|reference|multiplier|attribute|interval|critical`
- `sets.yml`: `sets.<id>.two-piece.modifiers`、`.four-piece.modifiers`
- `divine_hearts.yml`: `divine-hearts.<id>.modifiers`、`.rules.normal-attack-element`、`.skill.*`、`.ultimate.*`
- `skill_trees.yml`: `trees.<id>.nodes.<id>.max-rank|ranks.<rank>.cost|modifiers|requirements.level|rebirth|nodes|exclusive-group`
- `regions.yml`: `regions.<id>.world|pos1.x|y|z|pos2.x|y|z|full-height|flags.<name>`
- `spawns.yml`: `spawns.<id>.enabled|region|max-alive|amount|definition|boss|interval-seconds|player-range|despawn-seconds`
- `encyclopedia.yml`: `categories.<id>.name|icon|entries`

## 安全な再読込

全ファイルの構文と参照を先に検証し、エラーがあれば適用しません。コンソールに示されたファイル名、定義ID、設定パスを修正してから再度実行してください。
