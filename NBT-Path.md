_NBT Path_ is derived from [JSON Path](https://goessner.net/articles/JsonPath/index.html#e2), and offers a way to select data from an NBT tag via a string expression.

For example, in order the value inside a nested NBT tag such as `{ root: { child1: { child2: "some value" } }}`, you could use the NBT Path expression `"$.root.child1.child2"`. When applying this expression to our NBT tag, you will get `"some value"` as a result.

The [`org.cyclops.cyclopscore.nbt.path`](http://cyclopsmc.github.io/CyclopsCore/org/cyclops/cyclopscore/nbt/path/package-summary.html) package contains helpers for creating and using _NBT Path_ expressions.