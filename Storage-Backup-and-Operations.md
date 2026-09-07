# 保存・バックアップ・運用

## 保存方式

`storage.yml` の `type` で選択します。

```yaml
type: SQLITE
```

対応値は `SQLITE`、`YAML`、`JSON`、`MYSQL`、`MARIADB` です。初期値はSQLiteです。プレイヤーはUUIDで管理され、ファイル／DBのI/Oは非同期で処理されます。

MySQL／MariaDB例:

```yaml
type: MYSQL
mysql:
  host: localhost
  port: 3306
  database: combatcoresystems
  username: ccs
  password: change-me
  parameters: "useSSL=false&serverTimezone=Asia/Tokyo"
```

認証情報を公開リポジトリへコミットしないでください。

## 自動保存とバックアップ

初期設定:

- 自動保存: 20分ごと
- データバックアップ: 12時間ごと
- 保持数: 7

```yaml
autosave-minutes: 20
backup-hours: 12
backup-retention: 7
```

手動操作:

```text
/ccsadmin save
/ccsadmin backup create
/ccsadmin backup list
/ccsadmin backup restore <id>
```

復元前には現在データの退避バックアップを自動作成します。復元後はコンソールにエラーがないか確認してください。

## JARのリリースバックアップ

データバックアップとは別に、ソースから配布JARを作るときは必ず次を使います。

```powershell
.\scripts\build-release.ps1
```

- 配布物: `releases/v<version>/CombatCoreSystems-<version>.jar`
- バックアップ: `backups/v<version>/CombatCoreSystems-<version>-<timestamp>.jar`

スクリプトは検証を通過した同一JARを両方へ保存します。リリース前後でSHA-256を比較すると、同一内容であることを確認できます。

## Git／GitHub運用例

```powershell
git switch -c feature/my-change
git add .
git commit -m "feat: describe the change"
git push -u origin feature/my-change
```

リリース時:

```powershell
.\scripts\build-release.ps1
git add .
git commit -m "chore: release v1.0.2"
git tag v1.0.2
git push origin main
git push origin v1.0.2
```

`pom.xml`、`CHANGELOG.md`、JAR、バックアップが同じバージョンであることを確認してからタグを付けます。
