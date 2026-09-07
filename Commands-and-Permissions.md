# コマンドと権限

`<値>` は必須、`[値]` は任意です。プレイヤー名を受け取る編集コマンドはUUIDに解決して保存します。

## プレイヤーコマンド

一般権限の親: `combatcoresystems.command.*`（初期値は全プレイヤー）

個別権限は `combatcoresystems.command.help`、`combatcoresystems.command.menu`、`combatcoresystems.command.open.stats`、`combatcoresystems.command.open.equipments`、`combatcoresystems.command.open.skilltree`、`combatcoresystems.command.open.rebirth`、`combatcoresystems.command.open.party`、`combatcoresystems.command.encyclopedia`、`combatcoresystems.command.setting.pvp`、`combatcoresystems.command.setting.hud`、`combatcoresystems.command.setting.controls`、`combatcoresystems.command.party` です。

| コマンド | 説明 |
|---|---|
| `/ccs` | メインメニュー |
| `/ccs help` | ヘルプ |
| `/ccs menu` | メインメニュー |
| `/ccs open stats` | ステータスGUI |
| `/ccs open equipments` | 装備GUI |
| `/ccs open skilltree` | スキルツリーGUI |
| `/ccs open rebirth` | 転生GUI |
| `/ccs open party` | パーティーGUI |
| `/ccs encyclopedia` | 図鑑GUI |
| `/ccs setting pvp on\|off` | 個人PvP設定 |
| `/ccs setting hud` | HUD表示切替 |
| `/ccs setting controls [value]` | 操作方式設定 |
| `/ccs party create` | パーティー作成 |
| `/ccs party invite <player>` | 招待 |
| `/ccs party accept\|decline` | 招待へ応答 |
| `/ccs party leave` | 脱退 |
| `/ccs party kick <player>` | 除名 |
| `/ccs party leader <player>` | リーダー譲渡 |
| `/ccs party disband` | 解散 |
| `/ccs party list` | メンバー表示 |
| `/ccs party chat <message>` | パーティーチャット |

`/ccs` 系はプレイヤー専用で、戦闘中は利用できません。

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

権限: `combatcoresystems.command.debug`

```text
/ccs debug on [duration]
/ccs debug off
/ccs debug schedule <delay> [duration]
/ccs debug status
/ccs debug cancel
```

期間・遅延は `10s`、`5m`、`1h` のように指定します。
