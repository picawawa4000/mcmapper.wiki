Biomes are stored as enum constants located in `<mcmapper/biomes/biomes.hpp>`. However, most of the code (especially biome search trees) works in terms of plain unsigned integers instead, which means that custom biomes can be very easily implemented as follows:

```
enum CustomBiomes {
    VANILLA_BIOME_ENUM_CONSTS,
    CUSTOM_BIOME_1,
    CUSTOM_BIOME_2,
    // ...
};

// ...

SearchTree genCustomSearchTree() {
    // This should be exported by the biome tree header, but it isn't (I'll change it eventually)
    static const ParameterRange defaultRange(-1.f, 1.f);

    std::vector<std::pair<NoiseHypercube, u16>> entries;

    // Add in all vanilla biome parameters (at some point, there will be a function to do this automatically)

    entries.push_back({NoiseHypercube(defaultRange, defaultRange, defaultRange, ParameterRange(0.5f, 0.6f), defaultRange, defaultRange, 0), CUSTOM_BIOME_1});
    entries.push_back({NoiseHypercube(defaultRange, defaultRange, ParameterRange(-0.4f, -0.2f), defaultRange, defaultRange, defaultRange, 0), CUSTOM_BIOME_2});

    return SearchTree(entries);
}
```

`VANILLA_BIOME_ENUM_CONSTS` is just a macro containing every vanilla biome, including the special declaration `THE_VOID = 0`, and should always appear at the beginning of every biome enum. Because of this, the default `Biome` enum is implemented as:

```
enum Biome {
    VANILLA_BIOME_ENUM_CONSTS
};
```

Note that all of this is untested in practice. I said that I would only document stable features, but since nothing is stable right now, this feels like a good place to start.