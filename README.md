<img src="pictures/icon.png" width="96" align="left" alt="Mac Fixes icon">

# Mac Fixes

Makes Minecraft: Java Edition feel right on a Mac. A Fabric mod for Minecraft 1.21 to 26.4.1.

<br clear="left">

![The menu](pictures/menu-icons.png)

## What it fixes

**Mouse and trackpad**
- Mouse wheels that run backwards or skip hotbar slots
- Trackpad swipes that fly through the hotbar
- Ctrl + click turning into a right-click
- The pointer slipping loose while you play
- Command + Shift + 4 and 5 not letting you pick an area

**Keyboard**
- The Globe (Fn) key and Caps Lock not working in Key Binds
- Held keys forgotten when a menu closes
- Option and Command shortcuts in text boxes
- Quitting by accident with Command + Q
- Option + Q to drop a whole stack

**Display**
- Optional low resolution mode for more FPS (Minecraft 26.3 and newer)

Every fix has its own button.

## The menu

Press **Command + comma**, or go to Options > Controls > Mouse Settings > Mac Fixes.

| Icons | Dyes | Simple |
|---|---|---|
| ![](pictures/menu-icons.png) | ![](pictures/menu-dyes.png) | ![](pictures/menu-simple.png) |

It is made of Minecraft's own buttons, font and items, so it changes with your resource pack.

## Download

- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/mac-fixes)
- [Modrinth](https://modrinth.com/mod/mac-fixes)
- [GitHub Releases](https://github.com/WalreMods/mac-fixes/releases)

CurseForge and Modrinth are still reviewing the mod, so those two pages may not open yet.

## Install

1. Install [Fabric](https://fabricmc.net/use/installer/). [Fabric API](https://modrinth.com/mod/fabric-api) is recommended.
2. Download the `.jar` from one of the pages above.
3. Put it in your `mods` folder.

## Servers

It sends nothing extra to servers and plays nothing for you, but no server has approved it. Check each server's rules first. Hypixel says to assume a mod is not allowed unless it fits its list, so don't use it there.

## For modders

### Switch off a fix your mod already does (no code)

In your `fabric.mod.json`:

```json
"custom": { "macfixes": { "disable": ["fix_scrolling"] } }
```

Players see that button greyed out with "Handled by Your Mod".

Ids: `fix_scrolling`, `swap_scroll_direction`, `trackpad_speed`, `wheel_steps`, `trackpad_taps`, `ctrl_click_is_left_click`, `lock_mouse`, `free_mouse_for_screenshots`, `globe_key`, `caps_lock_key`, `keep_walking_after_menus`, `mac_text_keys`, `press_cmd_q_twice`, `low_resolution`

### Use the API

Compile against the jar (`compileOnly`) and add an entry point:

```json
"entrypoints": { "macfixes": ["com.example.MyMacFixesPlugin"] }
```

```java
public class MyMacFixesPlugin implements macfixes.api.MacFixesPlugin {
    @Override
    public void onMacFixes(macfixes.api.MacFixesApi api) {
        // Your own on/off button in the Mac Fixes menu, saved for you
        api.addToggle("mymod:zoom_scroll", "Zoom Scrolling", "Scroll to zoom.", true, on -> MyMod.zoom = on);

        // Your screen reads raw scrolling itself
        api.leaveScrollingAloneWhen(() -> MyMod.isMapOpen());

        // Take over a fix, with a reason players can read
        api.disableFix("globe_key", "My Mod uses the Globe key.");

        boolean trackpad = api.isTrackpad();
    }
}
```

Only the `macfixes.api` package is kept stable. A crash inside an add-on's startup code is caught and logged, so it doesn't take the game down.

## Found a problem?

Open an **Issue** and say which Minecraft version, Mac and mouse you have.

## License and credits

All Rights Reserved. See [LICENSE.txt](LICENSE.txt). The code and text were written by AI (Claude). Idea, choices and icon by Walre.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
