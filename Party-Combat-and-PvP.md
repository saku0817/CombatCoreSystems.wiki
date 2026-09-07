# パーティー・戦闘状態・PvP

## パーティー

1パーティーは最大4人です。招待の有効時間は60秒で、メンバー同士のダメージは無効です。

```text
/ccs party create
/ccs party invite Steve
/ccs party accept
/ccs party decline
/ccs party list
/ccs party chat パーティー向けメッセージ
/ccs party leader Alex
/ccs party kick Steve
/ccs party leave
/ccs party disband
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
