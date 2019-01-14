Using the [Ingredient Components](https://github.com/CyclopsMC/CommonCapabilitiesAPI/wiki/Ingredient-Components) abstraction layer from CommonCapabilities, CyclopsCore introduces the [Ingredient Collections API](http://cyclopsmc.github.io/CyclopsCore/org/cyclops/cyclopscore/ingredient/collection/IIngredientCollection.html), which forms a set of interfaces and classes that make it possible to store and query ingredient component instances in a generic way.

Here's a short example of some things that are possible with this API:
```java
IIngredientCollectionMutable<ItemStack, Integer> myCollection
    = new IngredientCollectionPrototypeMap<>(IngredientComponent.ITEMSTACK);

// Add an item to the collection
myCollection.add(new ItemStack(Items.APPLE, 1));

// The following item will stack with the previous instance
myCollection.add(new ItemStack(Items.APPLE, 1));

// The following will NOT stack, because it has a different meta value
myCollection.add(new ItemStack(Items.APPLE, 1, 1));

// Even though this is a different object, it _will_ reduce the stacksize of the internal apple.
myCollection.remove(new ItemStack(Items.APPLE, 1));

// This will return an iterator that emits all items that have the `Items.APPLE` item.
myCollection.iterator(new ItemStack(Items.APPLE, 1), ItemMatch.ITEM);

// This will return an iterator that emits all items that have the `Items.APPLE` item AND meta value 0.
myCollection.iterator(new ItemStack(Items.APPLE, 1, 0), ItemMatch.ITEM | ItemMatch.DAMAGE);
```

Obviously, there's much more you can do with this API.
It supports different types of [datastructures](#datastructures),
compatibility with the Java Stream API,
[NBT serialization and other helpers](#helpers),
integration with the [`IIngredientComponentStorage`](https://github.com/CyclopsMC/CommonCapabilitiesAPI/wiki/Ingredient-Components#storage) interface,
efficient algorithms to [calculate diffs between collections](#difference-calculation),
and more!

# Datastructures

Two categories of datastructures exist within this API.
On the one hand you have plain collections that handle ingredients as-is.
On the other hand you have collections that will _stack_ equal ingredients.
These stacking collections implement the [`IIngredientCollapsedCollection`](http://cyclopsmc.github.io/CyclopsCore/org/cyclops/cyclopscore/ingredient/collection/IIngredientCollapsedCollection.html) interface.

## Non-stacking collections

* [IngredientArrayList]: (http://cyclopsmc.github.io/CyclopsCore/org/cyclops/cyclopscore/ingredient/collection/IngredientArrayList.html): An ingredient collection backed by an `ArrayList`. This is good for random-access in a collection of ingredients with a fixed order.
* [IngredientLinkedList](http://cyclopsmc.github.io/CyclopsCore/org/cyclops/cyclopscore/ingredient/collection/IngredientLinkedList.html): An ingredient collection backed by a `LinkedList`. This is good for iteration over collection of ingredients with a fixed order.
* [IngredientHashSet](http://cyclopsmc.github.io/CyclopsCore/org/cyclops/cyclopscore/ingredient/collection/IngredientHashSet.html): An ingredient collection backed by a `HashSet`. This is good for very fast lookups by exact instance.
* [IngredientTreeSet](http://cyclopsmc.github.io/CyclopsCore/org/cyclops/cyclopscore/ingredient/collection/IngredientTreeSet.html): An ingredient collection backed by a `TreeSet`. This is good for fast lookups by exact instance, _and_ efficiently maintaining a sorted collection.

## Stacking collections
* [IngredientCollectionPrototypeMap](http://cyclopsmc.github.io/CyclopsCore/org/cyclops/cyclopscore/ingredient/collection/IngredientCollectionPrototypeMap.html): 
* [](): 
* [](): 

# Helpers

TODO

# Difference Calculation

TODO