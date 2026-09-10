# トラブルシューティング

## プラグインが起動しない

1. `java -version` が25か確認します。
2. Paper 26.2か確認します。
3. コンソールの最初の例外を確認します。
4. 設定の `data-version` が現在のプラグインより新しくないか確認します。

## reloadが失敗する

再読込は全定義の検証に成功した場合だけ反映されます。コンソールに示されたファイル、設定パス、定義IDを修正してください。YAMLではインデント、コロン後の空白、列挙値の大文字表記を特に確認します。

## `/ccs` が開かない

- プレイヤーから実行してください。
- 戦闘中ではないか確認してください。
- `combatcoresystems.command.ccs` 権限を確認してください。
- 管理者は `/ccsadmin edit force off <player>` で戦闘状態を解除できます。

## forceで対象が見つからない

対象はオンラインである必要があります。名前を省略できるのはプレイヤー実行時だけです。コンソールでは `/ccsadmin edit force on <username>` のように名前を指定してください。

## Placeholderが置換されない

PlaceholderAPIが正常に起動し、CombatCoreSystemsより先に利用可能になっているか確認します。プレースホルダーは `%ccs_...%` 形式です。

## MySQL／MariaDBへ接続できない

`storage.yml` のホスト、ポート、DB名、ユーザー、パスワードを確認します。DBユーザーにテーブル作成・読書き権限が必要です。切り分け時はバックアップ後にSQLiteへ戻して起動確認します。

## パフォーマンスが低下する

- `hud.update-ticks` を大きくする
- `text-display.max-per-player` を下げる
- `performance.max-operations-per-tick` を調整する
- スポーン定義の `max-alive` と範囲を見直す
- `/ccsadmin debug` は調査時のみ有効にする

## 復旧の基本手順

1. サーバーを停止します。
2. 現在の `plugins/CombatCoreSystems/` を退避します。
3. 正しいJARバージョンを確認します。
4. `/ccsadmin backup list` で対象を確認し、復元します。
5. 起動後、レベル、装備、パーティー、リージョンを確認します。
