# Swap App

Automatic >50% / <50% bottom swapping for Elsword. It watches the boss HP bar
and swaps your two bottoms at 50% boss HP.

## Download

**[Download Swap App](https://github.com/Hax52/swap-app/releases/latest/download/Swap.App.zip)**
(always the newest version). Or get `Swap.App.zip` from the
[Releases page](https://github.com/Hax52/swap-app/releases/latest).

Unzip it anywhere you can save files, and double-click `Swap App.exe`. If Windows
shows a warning for a new app, choose More info -> Run anyway. Say Yes to the
administrator prompt (needed to send clicks and keys to the game), then follow
the Setup checklist.

Windows 10/11. No install needed.

## Keep the Inventory and Character window clear

> [!WARNING]
> **Don't let anything cover your Inventory (I) or your Character window (U).**
> Swap App can only use what it sees on the screen. If something is on top of them, it
> can't find your spare bottom or can't tell that the swap worked.

![The Character window and the Inventory side by side with nothing on top of them. Outlined in yellow: both title bars, the inventory tabs, the spare bottom and the page numbers.](images/inventory-and-character.jpg)

The app reads the parts outlined in yellow. Keep these off both windows:

- chat, party and other game windows (also don't let the two windows overlap each other)
- overlays: FPS counter, damage meter, Discord, recording tools
- other programs, and the Swap App window itself

## How it works

It only reads the screen and sends ordinary mouse and keyboard input. It never
reads or changes the game's memory and never touches the game files.

From version 2.3 on, it asks you once if it may send mistake notes, to help fix bugs. If you say
Yes, it sends a short text to its maker when a swap goes wrong. No pictures, names or chat.
Without a Yes, nothing is sent.
