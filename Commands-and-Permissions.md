# コマンドと権限

v1.4.4追加:

- `/ccs status`：本人だけへステータスをチャット表示。戦闘中も可。権限`combatcoresystems.command.status`。
- `/ccsadmin menu`：ゲーム内管理GUI。権限`combatcoresystems.admin.menu`。個体編集には`combatcoresystems.admin.itemstats`も必要。付与・他のコマンド実行には従来の個別権限も必要。
- 管理コマンドの対象で`@s`・`@p`・`@a`・`@r`・`@e[type=player]`等を使用可能。オンラインのプレイヤーにだけ適用。
- 例：`/ccsadmin edit force off @s`、`/ccsadmin itemlevel 10 @s`、`/ccsadmin edit level @a set 10`。
- `/ccsadmin give item`の数量は1～2304。複数対象では各対象へ順次実行。

詳細・変更理由は[v1.4.4ガイド](v1.4.4)。

v1.4.3追加: `/ccsadmin itemlevel <level> [player]`（権限 `combatcoresystems.admin.itemlevel`）。対象の利き手のCCS武器・装備を指定Lvに変更し、残りEXPを0にします。プレイヤー省略時は自分、コンソールは対象指定必須。限界突破・サブステ抽選結果は維持します。

`<値>` は必須、`[値]` は任意です。プレイヤー名を受け取る編集コマンドはUUIDに解決して保存します。

## プレイヤーコマンド

一般権限の親: `combatcoresystems.command.*`（初期値は全プレイヤー）

個別権限は `combatcoresystems.command.help`、`combatcoresystems.command.menu`、`combatcoresystems.command.open.stats`、`combatcoresystems.command.open.equipments`、`combatcoresystems.command.open.skilltree`、`combatcoresystems.command.open.rebirth`、`combatcoresystems.command.open.party`、`combatcoresystems.command.encyclopedia`、`combatcoresystems.command.setting.pvp`、`combatcoresystems.command.setting.hud`、`combatcoresystems.command.setting.controls`、`combatcoresystems.command.party` です。

| コマンド | 説明 |
|---|---|
| `/ccs` | ヘルプ |
| `/ccs help` | ヘルプ |
| `/ccs menu` | メインメニュー |
| `/ccs open stats` | ステータスGUI |
| `/ccs open equipments` | 装備GUI |
| `/ccs open skilltree` | スキルツリーGUI |
| `/ccs open rebirth` | 転生GUI |
| `/ccs open party` | パーティーGUI |
| `/ccs open enhancement` | 強化・変換GUI |
| `/ccs open settings` | 設定GUI |
| `/ccs skill` | 手持ちCCS武器のスキル |
| `/ccs ultimate` | 手持ちCCS武器の必殺技 |
| `/ccs open encyclopedia` | 図鑑GUI |
| `/ccs setting pvp on\|off` | 個人PvP設定 |
| `/ccs setting hud` | HUD表示切替 |
| `/ccs setting controls [value]` | 操作方式設定 |
| `/ccs open party create` | パーティー作成 |
| `/ccs open party invite <player>` | 招待 |
| `/ccs open party accept\|decline <inviter>` | 招待へ応答 |
| `/ccs open party leave` | 脱退 |
| `/ccs open party kick <player>` | 除名 |
| `/ccs open party leader <player>` | リーダー譲渡 |
| `/ccs open party disband` | 解散 |
| `/ccs open party list` | メンバー表示 |
| `/ccs open party chat <message>` | パーティーチャット |

`/ccs` 系はプレイヤー専用です。`skill`・`ultimate`は戦闘中も使えます。ほかの一般コマンドは戦闘中に使えません。追加権限は`combatcoresystems.command.skill`、`.ultimate`、`.open.encyclopedia`、`.open.enhancement`、`.open.settings`です。

## 管理コマンド

管理権限の親: `combatcoresystems.admin.*`（初期値はOPのみ）

個別権限は `combatcoresystems.admin.level`、`.exp`、`.give`、`.spawn`、`.buff`、`.attribute`、`.force`、`.region`、`.backup`、`.encyclopedia`、`.reload`、`.save`、`.storage.alert` です。

| コマンド | 説明 |
|---|---|
| `/ccsadmin edit level <player> set\|add\|remove <value>` | レベル編集 |
| `/ccsadmin edit exp <player> set\|add\|remove <value>` | 経験値編集 |
| `/ccsadmin edit buff add\|remove <player> <id>` | バフ編集 |
| `/ccsadmin edit attribute add\|remove <player> <attribute>` | 属性付着編集 |
| `/ccsadmin edit force on\|off [username]` | 戦闘状態を強制変更 |
| `/ccsadmin give item <player> <id> <amount>` | 定義アイテム付与 |
| `/ccsadmin spawn mob\|boss <x> <y> <z> <id>` | Mob／Boss生成 |
| `/ccsadmin region wand` | 選択ツール取得 |
| `/ccsadmin region pos1\|pos2` | 現在位置を選択 |
| `/ccsadmin region create\|delete\|info <id>` | リージョン管理 |
| `/ccsadmin region list` | リージョン一覧 |
| `/ccsadmin region flag ...` | フラグ編集 |
| `/ccsadmin backup create` | バックアップ作成 |
| `/ccsadmin backup list` | バックアップ一覧 |
| `/ccsadmin backup restore <id>` | 復元 |
| `/ccsadmin encyclopedia unlock\|reset ...` | 図鑑編集 |
| `/ccsadmin reload` | 設定再読込 |
| `/ccsadmin save` | 全データ保存 |

### forceの対象規則

- プレイヤーが `[username]` を省略: 自分を対象
- 名前を指定: 指定したオンラインプレイヤーを対象
- コンソール: `[username]` の省略不可

`edit element` は旧設定との互換用に残していますが、通常は `edit attribute` を使ってください。

## デバッグ

権限: `combatcoresystems.admin.debug`

```text
/ccsadmin debug on [duration]
/ccsadmin debug off
/ccsadmin debug schedule <delay> [duration]
/ccsadmin debug status
/ccsadmin debug cancel
```

期間・遅延は `10s`、`5m`、`1h` のように指定します。

`on`の期間省略時は10分です。`off`と`cancel`は記録・予約を両方停止します。記録対象は実行者自身の攻撃で、倍率・対象UUID・最終ダメージ・会心をチャット、コンソール、`plugins/CombatCoreSystems/logs/debug/YYYY-MM-DD.log`へ出力します。[操作例](v1.3.0#debug)も参照してください。
