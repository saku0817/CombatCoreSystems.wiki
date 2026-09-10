# パーティー・戦闘状態・PvP

## パーティー

1パーティーは最大4人です。招待の有効時間は60秒で、メンバー同士のダメージは無効です。

```text
/ccs open party create
/ccs open party invite Steve
/ccs open party accept Steve
/ccs open party decline Steve
/ccs open party list
/ccs open party chat パーティー向けメッセージ
/ccs open party leader Alex
/ccs open party kick Steve
/ccs open party leave
/ccs open party disband
```

## PvP

サーバー全体の初期値は `config.yml` の `pvp-enabled` です。プレイヤー側は次で個人設定を変更します。

```text
/ccs setting pvp on
/ccs setting pvp off
```

## 戦闘状態

最後の攻撃・被弾から `combat-duration-seconds` 秒間（初期値10秒）維持されます。戦闘中は `/ccs` 系メニューを開けません。

管理用の強制変更:

```text
/ccsadmin edit force on
/ccsadmin edit force off
/ccsadmin edit force on Steve
/ccsadmin edit force off Steve
```

- 名前省略: 実行したプレイヤー自身
- 名前指定: 指定したオンラインプレイヤー
- コンソール: 名前指定が必須

状態の切り替わりは公開APIの `CombatStateEvent` でも監視できます。

## GUIと戦闘退出違反

`/ccs open party`から招待・招待の承認/辞退・退出、リーダーによる除名/移譲/解散を通常タップで操作できます。

戦闘中に退出すると違反を1件記録します。各違反は発生から24時間で個別に失効します。オフラインも経過時間に含みます。未失効の違反が4件になるとLvが1下がり、件数がリセットされます。旧データは保存時刻を基準に移行します。詳細は[v1.3.0ガイド](v1.3.0)を参照してください。
