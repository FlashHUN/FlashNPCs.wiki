# Trading

Trading in this mod is very similar to how vanilla Villagers work, but there's no limit on stock, you don't get xp from it, and you can trade up to 3 items for up to 3 items in exchange.

## Making a trader

To make an NPC a trader, you need to give it trades through the Npc Builder Screen. Press the *Trades* button in the bottom right corner and it should open the **Trade Editor Screen**.

You can give up to 12 trades to an NPC. Trades need to have at least one input and one output item (left and right of the arrow).

![Trade Editor Screen](https://drive.google.com/uc?export=view&id=1JzuQNIT-xvF5fR6yPxz17C9uvEDIbT1P)

## Trading

To open the **Trades Screen**, simply interact with the NPC. If the NPC has any dialogue, that will get opened instead and you'll need to make a node in it with the *openTrades* function attached.

If you have the required items in your inventory, you can click on the trade and you'll magically get your items. Otherwise, the trade will be grayed out.

You can use your mousewheel to scroll up and down.

![Trades Screen](https://drive.google.com/uc?export=view&id=1FPeyDkltGpjTuRuW_FdPGSqQ3L79WKZE)
