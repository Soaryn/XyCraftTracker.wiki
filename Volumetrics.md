# Introduction
Welcome to using Volumetrics! Hopefully this will provide you with enough understanding of how to use the system to be able to smoothly build your ideas rapidly.

## What does `Volumetrics` Provide
A performant volume lookup system with serialization and networking solutions. This should handle everything for you in regards to keeping the volume in place, but you can of course instruct the systems of what your needs are. Should they be data persistence, in memory only, only on server/client, etc. 
There are also a couple utilities that were in `XyCraft` (such as the `NetworkHandler`) that have been moved over to `Volumetrics`.

## Pulling `Volumetrics` into your dev environment

`build.gradle`
```gradle
repositories {
   mavenCentral()
}

// It is recommended to put `volumetrics_version` in your gradle/libs.versions.toml file as seen below with the version you are targeting.
// This will help keep your dependencies clean.
dependencies {
    implementation libs.volumetrics
}
```

`gradle/libs.versions.toml` (You may need to create this file in the gradle folder)
```toml
[versions]
volumetrics = { strictly = "[1.0.16,)", prefer = "1.0.16" }

[libraries]
volumetrics = { group = "tv.soaryn", name = "volumetrics", version.ref = "volumetrics" }
```

## Using `Volumetrics` in production
It is recommended, and in fact requested, to setup the `Volumetrics` mod as a dependency on something like `CurseForge` rather than using jar-in-jar. This will allow quite a bit more transparency to the player using your mod, helping them to understand which version they are adopting (should they need to); as well as allow them to more simply update the library. It is not strictly required, but would be appreciated (having used jar-in-jar mods in the past as both dev and player) it has often been a pain point on the player's end to understand why suddenly a mod was present when it is clearly not in the list of downloaded content.

Any support through `CurseForge` is greatly appreciated.

-----

# Primer
Before we get started it is probably best we try to discuss what some things are and why we would use them. 

## What is a `Volume`?
In the context of Minecraft and how we will be using them, a volume is a three dimensional region in a level used as a data container (not to be confused with region files). There are two main parts to a volume: The data structure (which will be `T`) and a `Cuboid` (which dictates the bounds of the region).

## When would I need a `Volume`?
Usually if you are doing lookups to see if something is within a region. For example, with XyCraft, there are several. One more notably is the Collector volume. This is small volume (or region) around the collector block when placed, and any items that would otherwise spawn in that volume, would be picked up immediately. We achieve this by having the item, when it is forming, look to see if it is in a volume rather than the other way around (the volume doing a constant lookup).

In short, if you are doing anything with AABBs for entity lookups or similar, a volume should compute faster in many cases.

## What is a `Cuboid`?
A cuboid is a fancy term for a rectangular prism. It can be represented by a width, height, and depth, but the data structure only stores two `longs`. These two values are the minimum and maximum corner of the region. This is something you usually control when adding your volumes to the world.

---
# Getting started

In order to get started there are two main things you will need during setup, the volume and the registry. This instruction set assumes you have some java understanding and a mod ready to start using the library. 

## The Volume

For this example, we will be breaking down `ExampleA` from the samples (which at the time of writing are not exactly publicly available at the moment) which is using the `IdVolume` class. This takes in a block position as a long for the
id to map out each volume.

```java
public record IdVolume(long id) implements IVolume {
    //... 
}
```

Ideally, your volume is your data container. Typically, you will want an id of some sort to be able to get this data
later on through the map.
For our common use cases, we can use the block position as a long for this.

### Serialization

Assuming we'd want to serialize our volume for persistent use across world starts, we will need a `Codec`. This will
ensure that when our level starts, our volumes with the proper ids are deserialized (or in other words, loaded in when the level loads). Since we only have the id, in this example, our codec is fairly simple and only needs to map a `long` when reading and writing.

```java
public static final MapCodec<IdVolume> CODEC = RecordCodecBuilder.mapCodec(instance -> instance.group(
        Codec.LONG.fieldOf("id").forGetter(IdVolume::id)
).apply(instance, IdVolume::new));
```

> [!NOTE]  
> You may want to try to keep this fairly simple in function as levels tend to save often. Too heavy of a method call here and you could cause unwanted performance hogs. A simple way around this, is to cache the data in the `forGetter` methods so they just need to fetch them rather than calculate them. Loading is (in theory) only done once on server start.

### Networking

There are often times we'd like to inform the client of a particular volume and where it is on the server. For this we'd
use a `StreamCodec`. Again, as with our codec, this example will be fairly trivial. 

```java
public static final StreamCodec<ByteBuf, IdVolume> STREAM_CODEC = StreamCodec.composite(
        ByteBufCodecs.LONG, IdVolume::id,
        IdVolume::new
);
```
> [!NOTE]  
> `ByteBufCodecs.LONG` does not exist before `1.21.5`.


### Type Getter

Within each `IVolume` is a `type()` method. This returns the type associated with the registry for this class. While you
CAN make a reusable type using suppliers and such, it is HIGHLY recommended to make a unique class / type for a given
volume registry. In this example, we are using the Sample's registry to show case what that would look like.

```java
public IVolume.Type<IdVolume> type() {
    return SampleVolumes.ExampleA.value();
}
```

### Putting it all together

After you construct the volume class, it could look something like this:

```java
public record IdVolume(long id) implements IVolume {
    public static IdVolume of(BlockPos pos) {
        return new IdVolume(pos.asLong());
    }

    public static final MapCodec<IdVolume> CODEC = RecordCodecBuilder.mapCodec(instance -> instance.group(
            Codec.LONG.fieldOf("id").forGetter(IdVolume::id)
    ).apply(instance, IdVolume::new));

    public static final StreamCodec<ByteBuf, IdVolume> STREAM_CODEC = StreamCodec.composite(
            ByteBufCodecs.LONG, IdVolume::id,
            IdVolume::new
    );

    @Override
    public IVolume.Type<IdVolume> type() {
        return SampleVolumes.ExampleA.value();
    }

    @Override
    public String toString() {
        return "VolumeA: [%s]".formatted(BlockPos.of(id).toShortString());
    }
}
```
While it is not strictly required to have a `toString()` it is exceptionally helpful during debugging to print out what
is best suited for your understanding. For instance, `BlockPos` is easier to read at times than the `long` id.
> [!NOTE]  
> The above example uses a `record` for the class, but if you have a volume that has *mutable data*, you will need to handle that appropriately. Volumes are mutable, but you should always keep the identifier constant.

## The Registry

Setting up the registry is relatively trivial. Where you want to put it is up to you, but you will need to make sure
that you register the `Map` which is most often done in the constructor of your mod.

```java
public static final DeferredVolumeRegister Map = DeferredVolumeRegister.createVolumes("modIdHere");
public static final DeferredVolume<IdVolume> ExampleA = Map.registerVolume("example_a", IdVolume.CODEC, IdVolume.STREAM_CODEC);

//This is usually called in your mod constructor
public static void register(IEventBus modBus) {
    Map.register(modBus);
}
```

# Using the Volumes

Once your volume is setup and registered, using it is remarkably simple.

## Adding

```java
    // posId is the block position as a long.
    // It is advised to minimize how often you go between the two since the BlockPos object in a lot of cases is just wasteful allocation
    FastVolumeLookup<IdVolume> lookup = FastVolumeLookup.of(level, SampleVolumes.ExampleA);
    IdVolume volume = new IdVolume(posId);
    Cuboid cuboid = Cuboid.of(posId, 10);
    if (lookup.add(volume, cuboid))
        lookup.broadcastAdd(level, pos, volume, cuboid);

```

## Lookup

Let's assume we are only reading and not manipulating the lookup. In this case we can use `ofOptional` and iterate
through the volumes with something like `nonCapturingForeach`.

```java
    FastVolumeLookup<IdVolume> lookup = FastVolumeLookup.ofOptional(level, SampleVolumes.ExampleA);
    if (lookup == null) return;

    lookup.nonCapturingForeach(
            5,
            level,
            (itLevel, it, entry, itLookup) -> {
                var volume = entry.getKey();
                //... do some action regarding the volume
                // Don't use local variables that are in the method above in this lambda, otherwise it becomes a capturing lambda
                // Some safeguards are in place to try to ensure you can't do this in practice, but they are not foolproof.
            }
    );
```
> [!CAUTION]
> `nonCapturingForeach` won't prevent you from using captured variables in compile time, but will (hopefully) throw an error when attempted in dev runtime. When in doubt, iterate over the volumes manually with the iterator or the array snapshot rather than using the foreach helper.


Now, understand this is when we are wanting to iterate over some volumes and use its data, but to
effectively check if something is within its field,
we should do this from the perspective of an `Actor`.

More clearly, an `Actor` is anything such as a mob, item entity, player, block, or anything really that has a block position. This
lookup is faster to do from its perspective, due to the simple nature it is a one to many lookup.
We keep the same starting point with accessing the lookup, but then we can call something like `find`.

```java
    FastVolumeLookup<IdVolume> lookup = FastVolumeLookup.ofOptional(level, SampleVolumes.ExampleA);
    if (lookup == null) return;

    boolean amIInField = lookup.find(player.blockPosition()).findAny().isPresent();
    //... do something with this knowledge
```

This will return that there is a field available. Do note, that the `find` will return a `Stream` of volumes that you can
iterate over and match precisely what you are looking for or even map out values for you to aggregate together. 

If you are wonder still why it is better to look up from say a player to find matching volumes, consider when there are multiple volumes overlapping. You would essentially lookup the same information over and over again, where as looking up from the player, you could find ALL of the volumes that match and short circuit out as soon as you find one if desired.

## Removing

Removing gets a little trickier if you don't have the instance of the volume already, but fortunately you have a few
options.
Regardless of the path, note a particular method used here `ofOptional` when accessing the lookup. This is useful on
removals or read only tasks, given you won't create a map entry should it be missing like `of` would. This however, does
return null if it is missing, so a null check after is needed.

We can choose to remove via a predicate, and in this case, we are using any volume that matches our id `posId`. This
will return a set of volumes that were removed for you to do what you desire, but more notably
one of the main things we should do with it, is send packet to the clients for which volumes have been removed.

```java
    FastVolumeLookup<IdVolume> lookup = FastVolumeLookup.ofOptional(level, SampleVolumes.ExampleA);
    if (lookup == null) return;

    var removed = lookup.remove(v -> v.id == posId);
    for (var volume : removed)
        lookup.broadcastRemoval(level, volume);
```

Something that is worth mentioning is that a volume's dimensions are constant. Meaning that if you want to have a field expand or shrink, depending on the size you may be better off making the cuboid the "max" size of this expansion and having logic check once you do the short circuit lookup above. If the ranges are large enough and the expansion isn't frequent, then there isn't really much wrong with removing the volume and placing a new one with new bounds. This is something to be investigated later, but for now none of the use cases required the field to actively change size.
