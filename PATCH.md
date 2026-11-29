# Source patch: Ecliptic Seasons Fabricated 26.2 + Voxy 0.2.19-beta

This patch ports the compatibility fix present in the upstream `26.2` source branch to the older distributed jar/source snapshot that crashes.

## 1. Add Mixin accessor

Create `src/client/java/com/teamtea/eclipticseasons/client/mixin/compat/voxy/ModelFactoryModelBlockStatePairAccessor.java`:

```java
package com.teamtea.eclipticseasons.client.mixin.compat.voxy;

import com.teamtea.eclipticseasons.common.mixin.condition.ConditionalMixin;
import net.minecraft.world.level.block.state.BlockState;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.gen.Accessor;

@Mixin(targets = "me.cortex.voxy.client.core.model.ModelFactory$ModelBlockStatePair")
@ConditionalMixin(value = "voxy", version = "0.2.19-beta")
public interface ModelFactoryModelBlockStatePairAccessor {
    @Accessor("model")
    int eclipticseasons$getModel();

    @Accessor("state")
    BlockState eclipticseasons$getState();
}
```

## 2. Register the accessor

In `src/client/resources/ecliptic-seasons.client.mixins.json`, append
`"compat.voxy.ModelFactoryModelBlockStatePairAccessor"` to the `client` array alongside the other Voxy mixins.

## 3. Replace tint-table list assumption

In `MixinModelFactory.java`, change the shadow field from:

```java
@Shadow @Final
private List<Pair<Integer, BlockState>> modelsRequiringBiomeColours;
```

to use a wildcard-compatible local view (the backing field's erasure remains `List`):

```java
@Shadow @Final
private List<Pair<Integer, BlockState>> modelsRequiringBiomeColours;
```

Inside `eclipticseasons$rebuildTintTable$Impl()`, before the tint iteration, normalize the list:

```java
List<?> coloursR = this.modelsRequiringBiomeColours;
int modelCount = coloursR.size();
if (biomeCount == 0 || modelCount == 0) return;

List<Pair<Integer, BlockState>> colours;
if (coloursR.getFirst() instanceof Pair) {
    colours = (List<Pair<Integer, BlockState>>) coloursR;
} else {
    colours = new ArrayList<>();
    for (Object o : coloursR) {
        if (o instanceof ModelFactoryModelBlockStatePairAccessor accessor) {
            colours.add(new Pair<>(accessor.eclipticseasons$getModel(),
                                   accessor.eclipticseasons$getState()));
        } else if (o != null) {
            EclipticSeasons.logger("Unknown Voxy model pair class " + o.getClass().getName());
        }
    }
}
```

Then keep the existing `for (Pair<Integer, BlockState> entry : colours)` tint-table loop. Preserve the existing upload size calculation based on the original `modelCount` only if all entries are normalized; for unknown entries, the safe implementation should size by `colours.size()` after normalization. In other words, allocate `MemoryBuffer((long) biomeCount * colours.size() * Integer.BYTES)` after `colours` has been prepared, so skipped unknown types cannot leave unwritten buffer bytes.

## Expected behavior

Voxy's `Pair` and `ModelBlockStatePair` representations are both handled. The seasonal tint refresh continues to run; Voxy and seasonal foliage support are not disabled.

## Build note

This repository is a patch/documentation repository, not the Ecliptic Seasons Gradle source checkout. Apply the source changes to the matching 26.2 source tree and build there. No binary jar is claimed or included.
