# PlaceholderAPI

PlaceholderAPIが導入されている場合、`ccs` 名前空間のプレースホルダーを自動登録します。未導入でもCombatCoreSystems単体の動作には影響しません。

## 基本例

```text
%ccs_level%
%ccs_exp%
%ccs_max_hp%
%ccs_atk%
%ccs_def%
%ccs_crit_rate%
%ccs_crit_damage%
%ccs_combat%
%ccs_party_id%
```

HUDや他プラグインのメッセージへ埋め込んで利用します。

```yaml
lines:
  - "<gold>Lv. %ccs_level%"
  - "<red>HP %ccs_hp% / %ccs_max_hp%"
  - "<yellow>ATK %ccs_atk%"
```

## 注意

- プレイヤーに紐づかない表示では空文字または既定値になる場合があります。
- 数値の丸め方はプレースホルダーごとに異なるため、表示先で確認してください。
- 利用可能な完全な一覧はv1.0.1の `/ccs help` と仕様書「PlaceholderAPI」を参照してください。
