### Adding shops is fairly simple! There's a [super brief sample in the github](https://github.com/GabeHasWon/StockableShops/blob/master/Stock/Shops/MerchantStock.cs), but some people may prefer a piece-by-piece description.
---
## Basics
The `StockedShop` class handles an individual's stock, rotation, conditions, and other things. Namely, it contains hooks for handling the stock and the stock itself.

The most basic form of a StockedShop (i.e. a new one without errors) looks like this:
```cs
public class Shop : StockedShop
{
    public override int NPCType => NPCID.Merchant;
    public override string RestockCondition => string.Empty;

    public override void SetupStock(NPC npc)
    {
    }
}
```

This is a shop that does nothing and is applied to the Merchant. When you want to add something to stock, use `FullStock.Add(new ShopItem(...));` in `SetupStock()`, such as follows:
```cs
    public override void SetupStock(NPC npc)
    {
        // Adds 2 KingStatues to the shop with a price of 10 silver each.
        // This overload for ShopItem's constructor uses an always-true condition alongside itself.
        FullStock.Add(new ShopItem(new Item(ItemID.KingStatue, 2) { shopCustomPrice = Item.buyPrice(0, 0, 10, 0) }));

        // This adds in 5 Queen Statues to the shop with a price of 20 gold each, but only after the world evil boss has been defeated.
        FullStock.Add(new ShopItem(Condition.DownedEowOrBoc, new Item(ItemID.QueenStatue, 5) { shopCustomPrice = Item.buyPrice(0, 20, 0, 0) }));

        // This is functionally the same as the above line, adding in 5 20 gold priced Queen Statues after the world evil is defeated.
        // This overload uses a Func<bool> to replicate a Condition, as Condition requires a localization key which isn't used by this mod by default.
        // If you or another mod want to showcase the conditions for shops (for QoL or some mechanic), use the Condition, Item overload.
        // Also, always check that Condition does not already have a member with the same functionality as your Func<bool>. 
        // This overload should only be used for arbitrary or temporary situations, such as debug or test conditions.
        FullStock.Add(new ShopItem(() => NPC.downedBoss2, new Item(ItemID.QueenStatue, 5) { shopCustomPrice = Item.buyPrice(0, 20, 0, 0) }));
    }
```

After `SetupStock()` is run, `stock` is populated, filling it with all items that were selected on that stock. It's important to note that conditions **will not** be checked if your restock condition doesn't account for them. By default, the restock condition for `StockedShop`s is once every day when the day starts (i.e. when 4:29AM turns to 4:30AM). So that means the stock will *always* restock during day, making `Condition.TimeNight` useless.

So, how would you change the restock condition? Simple! Override the `ShouldRestockShop()` hook and return whatever condition(s) you'd like. The default implementation uses `ShouldRestockShop()` alongside `Update()` to confirm the day has switched and that stock needs to be refreshed. Alongside this, make sure you set your `StockedShop`'s `RestockCondition` override to a helpful sentence on how the shop restocks. This helps other modders and player know how your shop works.

That covers all basic functionality. I'll likely go over further functionality in a future update.