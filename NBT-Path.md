_NBT Path_ is derived from [JSON Path](https://goessner.net/articles/JsonPath/index.html#e2), and offers a way to select data from an NBT tag via a string expression. NBT Path uses the same syntax as JSON Path, which is possible due to NBT's JSON-like nature.

For example, in order the value inside a nested NBT tag such as `{ root: { child1: { child2: "some value" } }}`, you could use the NBT Path expression `"$.root.child1.child2"`. When applying this expression to our NBT tag, you will get `"some value"` as a result.

The [`org.cyclops.cyclopscore.nbt.path`](http://cyclopsmc.github.io/CyclopsCore/org/cyclops/cyclopscore/nbt/path/package-summary.html) package contains helpers for creating and using NBT Path expressions, with [`NbtPath`](http://cyclopsmc.github.io/CyclopsCore/org/cyclops/cyclopscore/nbt/path/NbtPath.html) being the main entry class.

Next to selecting nested fields, other expressions are supported as well:

| Expression | Description |
|------------|-------------|
| `$` | Root tag |
| `@` | Current tag |
| `.fieldName` | Field by name. |
| `["fieldName"]` | Field by name. (accepts special characters) |
| `[1]` | List element by index. |
| `..` | Parent tag |
| `*` | All children. Works on NBT lists or NBT tags. |
| `[fieldA,fieldB,fieldC]` or `[0,3,5]` | A selection of NBT tag fields by names, or NBT list elements by indexes. The combination of fields and indexes is not allowed. |
| `[0:10:2]` | List slice operator, corresponding to `[start:end:step]`. Only _start_ is required, the other elements may be omitted. |
| `?()` | Filter expressions over NBT tags or lists. (e.g. `[?(@.childName < 10)]`) |

# Examples

## Get a nested child

NBT:
```
{
 a: {
  b: {
   c: "V"
  }
 }
}
```

NBT Path: `$.a.b`

Output:
```
{
 c: "V"
}
```

## Get a nested child with special characters in its name

NBT:
```
{
 a*: {
  b: {
   c: "V"
  }
 }
}
```

NBT Path: `$["a*"].b`

Output:
```
{
 c: "V"
}
```

## Get all children of a tag

NBT:
```
{
 a: {
  b: "B",
  c: "C"
 }
}
```

NBT Path: `$.a*`

Output:
```
[
 "B",
 "C"
]
```

## Get all children of a list

NBT:
```
{
 a: [
  "B",
  "C"
 ]
}
```

NBT Path: `$.a*`

Output:
```
[
 "B",
 "C"
]
```