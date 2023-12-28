## Contents
1. [Idea behind bukkit-gui](#idea-behind-bukkit-gui)
   - [CustomInventory and the builder](#custominventory-and-the-builder)
   - [InventoryItem](#inventoryitem)
   - [The different groups](#the-different-groups)
2. [Terminology](#terminology)

## Idea behind bukkit-gui

The idea behind bukkit-gui is to be able to easily create user interfaces that scale
and can vary in complexity, even dynamically.<br/>

The core consists of a primary wrapper `CustomInventory` that wraps around a
content attribute `InventoryContentView` acting as an abstract adapter that can represent
anything within a 2D pane. The idea is that developers can easily swap out
content for anything content related if they want to.

### CustomInventory and the builder

The `CustomInventory` is a manging class for a single Bukkit inventory that can be
shown to an arbitrary number of players (also called _viewers_) simultaneously. It is
updated internally in a certain interval. Inventories can be built manually
(recommended for complex applications) or using an inventory builder called
`CustomInventoryBuilder`.

[**For more read here**]()

### InventoryItem

A custom inventory also needs to contain items a viewer can interact with. For this we
have `InventoryItem`, representing a potentially interactable item, that also
can act as an ItemStack factory.

[**For more read here**]()

### The different groups

As already mentioned above, a content attribute represents the head of all
content within a custom inventory. There is a bunch of different default views
(referring to content), that basically enable everything you will ever need for your
inventories. Here an overview:

1. [**InventoryStorageLayer**]()<br/>
   This is the most important one, since it is basically representing what the player
   sees and interacts with (or leaf in a tree of content view nodes). It is a register
   for *InventoryItem*s at specific locations.<br/>
   _Populator: InventoryStoragePopulator_
2. [**InventoryLayerGroup**]()<br/>
   As the name suggests, it is a collection of ordered layers, that themselves are also
   just *InventoryContentView* instances. Using the layer group you can theoretically add
   many trees of views.<br/>
   _Populator: InventoryLayerPopulator_
3. [**InventoryPageGroup**]()<br/>
   This is a group that automatically handles pagination based off of the (manually
   inserted) pages you give it. You can easily add, remove and handle pages. Even edit
   everything pagination related if you want to. A page is also just any content view.
   <br/>
   _Populator: InventoryPagePopulator_
4. [**InventoryDynamicPageGroup**]()<br/>
   This is a group that is somewhat similar to the _InventoryPageGroup_, in the essence
   that it is a wrapper around a page group. It automatically handles creation and
   deletion of pages when you add or remove elements that should be visible within the
   inventory. It provides the same and more options like a page group.<br/>
   _Populator: InventoryDynamicPagePopulator_

With that you have an overview of the most important layers and content views.

## Terminology

- **View** and **content view**<br/>
  Content view and view are used equivalently and represent the abstract content view,
  that acts as the content displayed in an inventory.