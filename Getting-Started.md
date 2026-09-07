# 導入ガイド

## 1. 必要なもの

- Java 25
- Paper 26.2サーバー
- `CombatCoreSystems-1.0.1.jar`

PlaceholderAPIとFloodgateは任意です。先に導入してからサーバーを起動すると自動連携します。

## 2. インストール

1. サーバーを停止します。
2. JARをサーバーの `plugins/` へ配置します。
3. サーバーを起動します。
4. `plugins/CombatCoreSystems/` に設定ファイルと保存先が生成されたことを確認します。
5. OPまたは管理権限を持つプレイヤーで `/ccsadmin save` を実行します。
6. `/ccs` でメニューが開くことを確認します。

## 3. 最初の確認

```text
/ccs help
/ccs open stats
/ccs setting pvp on
/ccsadmin edit level <player> set 10
/ccsadmin edit exp <player> add 500
```

戦闘状態を試す場合:

```text
/ccsadmin edit force on
/ccsadmin edit force off
/ccsadmin edit force on Steve
```

プレイヤー実行時は名前を省略すると自分が対象です。コンソールは名前が必須です。対象はオンラインである必要があります。

## 4. 設定変更

YAMLを編集した後に実行します。

```text
/ccsadmin reload
```

構文や定義にエラーがある場合は既存設定を維持して再読込を中止します。`data-version` がプラグインの対応値より新しい場合は、安全のため起動を停止します。

## 5. アップデート

1. `/ccsadmin save` を実行します。
2. `/ccsadmin backup create` でデータバックアップを作成します。
3. サーバーを停止します。
4. 古いJARを別の場所へ保管し、新しいJARに置き換えます。
5. 起動後にコンソールと基本機能を確認します。

配布JARをソースから作る場合は [保存・バックアップ・運用](Storage-Backup-and-Operations) を参照してください。
