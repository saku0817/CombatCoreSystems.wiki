# CombatCoreSystems Wiki

CombatCoreSystemsは、Paper 26.2 / Java 25向けのARPG・オープンワールドRPG基盤です。PvEとPvP、成長、装備、属性反応、カスタムMob、パーティー、図鑑、GUI、永続化を一つのプラグインで扱います。

## はじめに

- v1.4.6の装備成長表・治癒力・追憶・戦闘/移動拡張: [v1.4.6ガイド](v1.4.6)
- YAML生成GPTへ渡す最新追加仕様: [v1.4.6差分](ChatGPT-YAML-v1.4.6)

- v1.4.5の弓・汎用Trigger／Action／Stack／Field: [v1.4.5ガイド](v1.4.5)
- YAML生成GPTへ渡す最新追加仕様: [v1.4.5差分](ChatGPT-YAML-v1.4.5)

- v1.4.4の装備抽選・セット条件・管理GUI・残響修正: [v1.4.4ガイド](v1.4.4)
- YAML生成GPTへ渡す追加仕様: [v1.4.4差分](ChatGPT-YAML-v1.4.4)
- v1.4.3の負荷対策・入力・限界突破・追加キー: [v1.4.3ガイド](v1.4.3)
- ChatGPTでYAMLを作る: [引き継ぎ書](ChatGPT-YAML-Handoff) と [完全参照](ChatGPT-YAML-Reference)

- v1.4.2のWebエディタ・Mob HP・神心・装備・入力ログ: [v1.4.2ガイド](v1.4.2)
- v1.4.1の表示・負荷対策・BE入力診断・設定キー: [v1.4.1ガイド](v1.4.1)

- 初めて導入する: [導入ガイド](Getting-Started)
- v1.4.0の武器・天賦・発動操作・設定キー・式: [v1.4.0ガイド](v1.4.0)
- v1.3.1の修正理由・変更前後・装備とスキル: [v1.3.1ガイド](v1.3.1)
- v1.3.0の操作・移行・設定例・debug: [v1.3.0ガイド](v1.3.0)
- 管理コマンドを探す: [コマンドと権限](Commands-and-Permissions)
- 定義ファイルを書く: [設定リファレンス](Configuration)
- 他プラグインから連携する: [開発者API](Developer-API)
- 障害に備える: [保存・バックアップ・運用](Storage-Backup-and-Operations)

## 対応環境

| 項目 | 内容 |
|---|---|
| プラグイン | CombatCoreSystems v1.4.5 |
| サーバー | Paper 26.2 |
| Java | 25 |
| PlaceholderAPI | 任意（導入時に `%ccs_...%` を提供） |
| Floodgate | 任意（存在時のみBedrock判定に使用） |

## 設計上の重要事項

- プレイヤーデータはUUIDで管理します。
- Bukkit/Paper APIの操作はメインスレッド、DBや継続的なdebugログの保存は非同期で処理します。設定保存・再読込は整合性のため直列化します。
- Minecraft標準の経験値・レベルとCCSの独自経験値・レベルは完全に独立しています。
- バニラ武器の攻撃力は設定値でCCS ATKへ変換し、バニラMobの標準防御力はCCS DEF 0として扱います。
- CCS武器は両手の有効武器をステータスへ加算します。近接・遠距離はホットバー/オフハンドに各1本まで、未指定は複数所持可能です。
- 1024を超えるCCS HPは仮想HPとして保持し、Minecraft内部HPへ比例変換します。
- 設定表示にはAdventure/MiniMessageを使用します。
- `/ccs` 系GUIは戦闘中に開けません。通常の戦闘状態は最後の攻撃・被弾から10秒です。

本Wikiは最終実装仕様書と各更新仕様に基づきます。最新の変更点はv1.4.5ガイドを参照してください。
