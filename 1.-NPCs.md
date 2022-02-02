# Customizable NPCs

NPCs are the core of the mod. Every feature relates to them.

## Getting Started

Creating an NPC is easy. Have an **Npc Editor** item in your hand

![Npc Editor](https://drive.google.com/uc?export=view&id=16jvbhPpCriKxFb9uMt6Hh2aITMAu90Kv)

and Use it on a block to spawn an NPC on top of it. A GUI will open once you place an NPC, this is what we'll call the **Npc Builder Screen** from now on. You can re-open this GUI by Using the Npc Editor item on an NPC. You can also delete NPCs you missplaced or simply don't want anymore by Attacking them with an Npc Editor.

*Note: I'm going to use the keybind names instead of the actual keybinds themselves in this wiki where applicable. By default, Use = Right Click, Attack = Left Click, Sneak = Shift.*

You can also save up to 20 pre-edited NPCs and later place them in the world with the **Save Tool**.

*Note: You have to be opped (have permission level 4+) and in Creative Mode to be able to use any of the items or commands in the mod. Once SMP friendly features are implemented, there'll be a list of items and their required permission levels on this wiki.*

NPCs are unique mobs that after a few seconds automatically teleport back to where they were spawned if they're moved, *currently* cannot ride any other entity and they cannot be damaged unless you have a conflicting mod installed (*people have reported the Epic Fight mod bypassing this*).

## Customization

![Npc Builder Screen](https://drive.google.com/uc?export=view&id=1CR9cwD1nvj5emkZ1xXjRjfBhWe-S-zMC)

This is the GUI where you can customize how your NPC looks and behaves.

*Note: While I try to make all of the features players can see localized, everything that only map makers and server owners will see in the mod are staying in English only to avoid confusion with this wiki.*

Contents:
 - *Name* - the name of your NPC. This will be displayed in dialogues.
 - Name Visibility (*Visible?*) - if this is ticked, the name of your NPC will be displayed above their head, just like it would for a player or any named mob.
 - Pose (default: *STANDING*) - a dropdown for the poses the NPC can have. Options are STANDING, CROUCHING and SITTING. This also changes the NPC's hitbox.
 - *Texture* - a link to an image. This will be the texture (think: player skin) the NPC will have. Some links/websites may not work, I recommend using [MineSkin](https://mineskin.org/). Cannot contain spaces.
 - *Slim?* - switch between 3px and 4px wide arms, just like the player model.
 - *Dialogue* - a dialogue file's name. If the specified dialogue file does not exist, it will be created from the default template once someone tries to load it by interacting with the NPC. Cannot contain spaces.
 - *Text Color* - The NPC's text color in dialogues. You can either adjust the sliders or input the RGB values into the fields below them. The slider colors will change depending on your adjustments so you can see what the color would be if you set it there. The box to the right of the sliders displays the final color.
 - *The NPC* - This is the NPC you're editing rendered on your screen. Any visual changes you make to it will be visible here.
 - *Trades* - This is where you can set the NPC's trades. See: [Trading](https://github.com/FlashHUN/FlashNPCs/wiki/Trading).
 - *Inventory* - You can change what items the NPC is holding and the armor they're wearing. You have to have the items you want to put on the NPC in your inventory.
 - *Confirm* - You have to press this button to confirm your changes once you're done editing the NPC, otherwise the changes will only be applied on your side. To everyone else, the NPC will stay the same.

*Note: the Name, Texture and Dialogue fields can only contain up to 200 characters.*

## Saving NPCs - The Save Tool
![Save Tool](https://drive.google.com/uc?export=view&id=13pNTB9CRtDXGwUMUhjnfVlYriXTQWXN2)
The Save Tool allows you to save up to 20 NPCs (per world) for later use. Sneak+Use it on an NPC to save it, then Sneak+Use it on a block to open your **Saved NPCs Screen**.![Saved Npcs Screen](https://drive.google.com/uc?export=view&id=16_nmEd_vZaTcEwmfCg9jy7ZPzkgRCEge)

Contents:
 - *Selected NPC* - Information about your selected NPC. A full render of it on the left, its actual name in the top middle, its dialogue (if it has any) in its text color below it, and its trades (if it has any) below its dialogue. Only up to 6 trades are displayed due to screenspace limitation (and laziness, but we don't talk about that).
 - *Saved NPC List* - This is the list in the middle of your screen, where you can select one of your saved NPCs.
 - *Place* - Pressing this button will place the selected NPC into the world on the block you used the Save Tool on and close this screen.
 - *Delete* - Delete the selected NPC from your saved NPCs.
 - *Rename* - Rename the selected NPC to the contents of the text field next to this button, but only "internally". The actual name of the NPC that will be placed in the world doesn't change.

