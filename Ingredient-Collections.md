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
```