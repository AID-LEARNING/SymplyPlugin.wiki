# Simple Item
## How to create Item:

```php
class MyItem extends Item
{
    public function __construct(string $name, string $id)
    {
        parent::__construct(new ItemIdentifier($id, ItemTypeIds::newId()), $name);
    }
    public function getItemBuilder(): ItemBuilder
    {
        return parent::getItemBuilder()
            ->setIcon("mytexture")
            ->addComponent(new DisplayNameComponent($this->getVanillaName()))
            ->setCreativeInfo(new ItemCreativeInfo(CategoryCreativeEnum::ITEMS, GroupCreativeEnum::CHEST));
    }
}
```

## How to register Item

```php
SymplyItemFactory::getInstance()->register(static fn() => new MyItem("My Item", "symply:myitem"));
```

***

# Tool Item
## Sword
## Pickaxe
## Shovel
## Hoe

***
# Armor
