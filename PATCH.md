# Source patch: Ecliptic Seasons Fabricated 26.2 + Voxy 0.2.19-beta

Ports the compatibility change found in the upstream Ecliptic Seasons Fabricated `26.2` source branch to the older supplied jar snapshot that crashes.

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

Append `"compat.voxy.ModelFactoryModelBlockStatePairAccessor"` to the `client` array in `src/client/resources/ecliptic-seasons.client.mixins.json`, next to the existing Voxy mixins.

## 3. Normalize model entries in `MixinModelFactory.java`

In `eclipticseasons$rebuildTintTable$Impl()`, replace the direct typed iteration over `modelsRequiringBiomeColours` with this normalization step before allocating the upload buffer. This deliberately handles each item individually, including a mixed list:

```java
List<?> coloursR = this.modelsRequiringBiomeColours;
if (biomeCount == 0 || coloursR.isEmpty()) return;

List<Pair<Integer, BlockState>> colours = new ArrayList<>();
for (Object o : coloursR) {
    if (o instanceof Pair<?, ?> pair) {
        colours.add((Pair<Integer, BlockState>) pair);
    } else if (o instanceof ModelFactoryModelBlockStatePairAccessor accessor) {
        colours.add(new Pair<>(accessor.eclipticseasons$getModel(),
                               accessor.eclipticseasons$getState()));
    } else if (o != null) {
        EclipticSeasons.logger("Unknown Voxy model pair class " + o.getClass().getName());
    }
}
if (colours.isEmpty()) return;

MemoryBuffer upload = new MemoryBuffer(
        (long) biomeCount * colours.size() * Integer.BYTES);
long pointer = upload.address;
```

Keep the existing per-entry tint calculation and upload logic, iterating over `colours` rather than the raw list. The original source already imports `ArrayList`, `List`, `Pair`, `BlockState`, and `EclipticSeasons`.

## Expected behavior

Both Voxy representations—`Pair<Integer, BlockState>` and `ModelBlockStatePair`—are supported, even if they occur in one list. Seasonal tint refresh remains enabled; this does not disable Voxy or seasonal foliage integration.

## Build note

This repository is a patch/documentation repository, not the Ecliptic Seasons Gradle source checkout. Apply the source changes to the matching 26.2 source tree and build there. No binary jar is included or claimed.
