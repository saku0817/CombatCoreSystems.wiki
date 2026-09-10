# CombatCoreSystems Wiki

CombatCoreSystemsは、Paper 26.2 / Java 25向けのARPG・オープンワールドRPG基盤です。PvEとPvP、成長、装備、属性反応、カスタムMob、パーティー、図鑑、GUI、永続化を一つのプラグインで扱います。

## はじめに

- 初めて導入する: [導入ガイド](Getting-Started)
- v1.3.1の修正理由・変更前後・装備とスキル: [v1.3.1ガイド](v1.3.1)
- v1.3.0の操作・移行・設定例・debug: [v1.3.0ガイド](v1.3.0)
- 管理コマンドを探す: [コマンドと権限](Commands-and-Permissions)
- 定義ファイルを書く: [設定リファレンス](Configuration)
- 他プラグインから連携する: [開発者API](Developer-API)
- 障害に備える: [保存・バックアップ・運用](Storage-Backup-and-Operations)

## 対応環境

| 項目 | 内容 |
|---|---|
| プラグイン | CombatCoreSystems v1.3.1 |
| サーバー | Paper 26.2 |
| Java | 25 |
| PlaceholderAPI | 任意（導入時に `%ccs_...%` を提供） |
| Floodgate | 任意（存在時のみBedrock判定に使用） |

## 設計上の重要事項

- プレイヤーデータはUUIDで管理します。
- Bukkit/Paper APIの操作はメインスレッド、ファイル・DBのI/Oは非同期で処理します。
- Minecraft標準の経験値・レベルとCCSの独自経験値・レベルは完全に独立しています。
- バニラ武器の攻撃力は設定値でCCS ATKへ変換し、バニラMobの標準防御力はCCS DEF 0として扱います。
- CCS武器はホットバーから自動認識し、同じ種別はホットバー/オフハンドに1本まで保持できます。
- 1024を超えるCCS HPは仮想HPとして保持し、Minecraft内部HPへ比例変換します。
- 設定表示にはAdventure/MiniMessageを使用します。
- `/ccs` 系GUIは戦闘中に開けません。通常の戦闘状態は最後の攻撃・被弾から10秒です。

本Wikiは最終実装仕様書とv1.3.0のソースコード・初期設定を基準にしています。
