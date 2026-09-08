# 開発者API

公開APIのルートパッケージは `com.github.saku0817.combatcoresystems.api.v1` です。BukkitのServicesManagerから取得します。

## API取得

```java
import com.github.saku0817.combatcoresystems.api.v1.CombatCoreApi;
import org.bukkit.Bukkit;
import org.bukkit.plugin.RegisteredServiceProvider;

RegisteredServiceProvider<CombatCoreApi> registration =
    Bukkit.getServicesManager().getRegistration(CombatCoreApi.class);

if (registration == null) {
    getLogger().warning("CombatCoreSystems API is unavailable");
    return;
}

CombatCoreApi ccs = registration.getProvider();
```

連携側の `plugin.yml` にはロード順を保証するため次を追加します。

```yaml
softdepend: [CombatCoreSystems]
```

## 戦闘状態を確認

```java
boolean active = ccs.combat().active(player.getUniqueId());
long remainingMs = ccs.combat().remainingMillis(player.getUniqueId());
```

## 経験値を付与

```java
ccs.progression().addExperience(player.getUniqueId(), 250);
```

## 属性を付着

```java
import com.github.saku0817.combatcoresystems.model.Element;

ccs.elements().attach(player.getUniqueId(), Element.FIRE, 5.0);
```

## 回復

```java
import com.github.saku0817.combatcoresystems.model.ReferenceStat;

long healed = ccs.healing().heal(
    player.getUniqueId(),
    target.getUniqueId(),
    ReferenceStat.HP,
    0.10
);
```

## スキル発動

```java
boolean activated = ccs.skills().activate(
    player.getUniqueId(),
    target.getUniqueId(),
    false // trueなら必殺技
);
```

## ダメージ要求

`DamageRequest` を組み立てて戦闘APIへ渡すと、`DamageResult` から最終値、会心、反応などを取得できます。値を固定せず、APIが返した結果を利用してください。

## イベント例

```java
import com.github.saku0817.combatcoresystems.api.v1.event.CombatStateEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public final class CombatListener implements Listener {
    @EventHandler
    public void onCombatState(CombatStateEvent event) {
        getLogger().info(event.getEntityId() + " entering=" + event.isEntering());
    }
}
```

公開イベント:

- `BeforeDamageEvent`（キャンセル可能）
- `AfterDamageEvent`
- `CombatStateEvent`
- `ElementReactionEvent`（Java APIの既存クラス名。ゲーム内の呼称は属性反応）
- `BossPhaseChangeEvent`

公開サービスにはPlayer、Progression、Combat、属性（Java API名はElement）、Damage、Heal、Buff、Equipment、Skill、Party、Mob、Encyclopediaがあります。API呼び出しはPaperのスレッド規則に従い、エンティティ操作はメインスレッドで行ってください。

v1.2.1ではメイン武器登録が廃止され、`EquipmentApi#equipMainHand`は互換維持のため残る非推奨のno-op（常に`false`）です。武器はプレイヤーのホットバーから自動認識されます。
