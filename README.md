# PS3 DS45 Compatibility

A controller compatibility plugin for using DualShock 4 (DS4) and
DualSense controllers alongside original PS3 controllers in games.

Some PS3 games have varying degrees of functionality with non-PS3
controllers, ranging from full compatibility to menu navigation only
or no functionality at all. This plugin aims to address these
compatibility issues.

## Contents

- [Use case](#use-case)
- [Requirements](#requirements)
- [Installation](#installation)
- [Tested games](#tested-games)
- [Limitations](#limitations)
- [Credits and license](#credits-and-license)

---

## Use case

The PlayStation 3 is somewhat unique among home gaming consoles in
its ability to support up to seven Bluetooth controllers simultaneously.
This makes it particularly useful for social gatherings and larger
local multiplayer sessions.

However, genuine PS3 controllers are becoming increasingly difficult
and expensive to acquire, and most people are unlikely to have seven
original controllers to hand.

Although the PS3 natively supports newer PlayStation controllers to
some extent, compatibility varies between games, ranging from limited
menu navigation to no functionality at all.

This plugin aims to address these compatibility issues by allowing
DualShock 4 and DualSense controllers to be used alongside original
PS3 controllers in supported games.

Only a limited selection of PS3 games support five to seven local
players.

See the archived list below for reference:

[PS3 games supporting 5–7 local players](https://en.wikipedia.org/w/index.php?title=PlayStation_3_accessories&oldid=450690597#Partial_list_of_games_that_support_5-7_players_offline)

[Back to contents](#contents)

---

## Requirements

This plugin was developed and tested on a Phat CECH model PS3 running
Evilnat 4.93 with Cobra v8.5, using webMAN MOD to inject the plugin
into the running game process.

multiMAN may also work, however instructions for its usage are not
provided in this guide.

- A PS3 running custom firmware with Cobra and webMAN MOD.
- A computer with [WinSCP](https://winscp.net/) installed.
- Your computer and PS3 connected to the same local network.
- A DS4 or DualSense connected to the PS3 and working in its menus.

Other firmware versions and setups have not been confirmed to work.

[Back to contents](#contents)

---

## Installation

### Quick navigation

1. [Find your PS3's IP address](#1-find-your-ps3s-ip-address)
2. [Connect using WinSCP](#2-connect-using-winscp)
3. [Copy the files](#3-copy-the-files)
4. [Start the game](#4-start-the-game)
5. [Load the plugin through webMAN MOD](#5-load-the-plugin-through-webman-mod)
6. [Connect controllers and test](#6-connect-controllers-and-test)

[Each time you play](#each-time-you-play)

### 1. Find your PS3's IP address

On the PS3, open:

**Settings → System Settings → System Information**

Note the IP address shown.

Alternatively, if using webMAN MOD, holding **Start + Select**
on a PS3 controller will display the IP address of the console.

### 2. Connect using WinSCP

1. Turn on the PS3 and make sure webMAN MOD's FTP server is enabled.
2. Open WinSCP and create a new connection:
   - **File protocol:** FTP
   - **Encryption:** No encryption
   - **Host name:** Your PS3's IP address
   - **Port:** 21
   - **Username/password:** Leave both fields blank.
3. Click **Login**.
4. If prompted for a username and password, leave both blank
   and press Enter to continue.

### 3. Copy the files

Using WinSCP, create the following folder if it does not already exist:

`/dev_hdd0/plugins/ds45pad/`

Copy these two files into it:

| File | Destination on PS3 |
| --- | --- |
| `ps3_ds45_compat.sprx` | `/dev_hdd0/plugins/ds45pad/ps3_ds45_compat.sprx` |
| `ds45pad.txt` | `/dev_hdd0/plugins/ds45pad/ds45pad.txt` |

> [!NOTE]
> If you already use DS45Pad, back up your existing configuration
> before replacing it.
>
> Keep the configuration filename exactly as `ds45pad.txt`.
> The plugin expects it at the path above.

### 4. Start the game

Launch the game normally on your PS3 and wait until its main menu
appears.

### 5. Load the plugin through webMAN MOD

1. On your computer, open a browser and enter your PS3's IP address.
2. Open webMAN MOD's **PS3MAPI → Game Plugins** page.
3. Select the running game's process, usually labelled **EBOOT.BIN**.
   Some games may display a different executable name.
   Select the game process, not VSH.
4. Choose an unused plugin slot. Any available slot is suitable.
5. Enter the following path:

   `/dev_hdd0/plugins/ds45pad/ps3_ds45_compat.sprx`

6. Click **Load** once.

> [!IMPORTANT]
> Load this plugin by itself. Do not also load the original
> `ds45pad_game.sprx` into the same game process.

### 6. Connect controllers and test

Return to the game's controller-assignment screen and try joining
a side or adding another player.

If the game still rejects a controller, disconnect and reconnect
it while the game and plugin remain running, then try again.

**NBA 2K11:** Reconnecting the DS4 and DualSense after loading
the plugin was required in the successful test.

### Each time you play

The plugin is loaded into the current game process. Exiting the
game clears it, so it is not necessary to manually unload the
plugin after playing.

After launching a game that requires the fix, repeat the
[webMAN MOD plugin-loading step](#5-load-the-plugin-through-webman-mod).

> [!WARNING]
> Do not add this game plugin to `boot_plugins.txt`.
> It is intended to be loaded into the running game process,
> not at system startup.

[Back to installation](#installation) |
[Back to contents](#contents)

---

## Tested games

The following table documents controller compatibility with
DualShock 4 and DualSense controllers on the PS3.

Games marked as having native support do not require this plugin.

| Game | Controller compatibility |
| --- | --- |
| FIFA 08 | ✅ Native support |
| FIFA 09 | ❔ N/A |
| FIFA 10 | ✅ Native support |
| FIFA 11 | ✅ Native support |
| FIFA 12 | ✅ Native support |
| FIFA 13 | 🔌 Plugin required |
| FIFA 14 | 🔌 Plugin required |
| FIFA 15 | ✅ Native support |
| FIFA 16 | ✅ Native support |
| FIFA 17 | ✅ Native support |
| FIFA Street 3 | ✅ Native support |
| NBA 2K11 | 🔌 Plugin required |
| NHL 2K10 | ✅ Native support |
| NHL 11 | ✅ Native support |
| WWE SmackDown vs. Raw 2011 | ✅ Native support |
| PES 2011 | ✅ Native support |

### Compatibility legend

- ✅ **Native support** — Works without the plugin.
- 🔌 **Plugin required** — Works with the plugin enabled.
- ❔ **N/A** — Compatibility status unavailable.

See [Limitations](#limitations) for further information on
the scope of testing.

[Back to contents](#contents)

---

## Limitations

The plugin has only been tested on a small selection of games.
As such, compatibility with other PS3 titles is not guaranteed.

However, as different games may use similar methods of checking
and handling controller input, there is a chance that this plugin
will also work with games that have not yet been tested.

Wired Xbox 360 controllers have unfortunately not been tested,
so compatibility with XInput devices is currently unknown.

The compatibility table is not intended to guarantee support
for every controller feature or every possible combination
of controllers.

If you test the plugin on a game not listed above, feel free
to open an issue with your results. Where possible, include
the game title, controller type and whether the plugin was
required.

[Back to tested games](#tested-games) |
[Back to contents](#contents)

---

## Credits and license

Based on [DS45Pad by Dobridp](https://github.com/Dobridp/DS45Pad).

Credit to Dobridp for the original DS45Pad project, which
this plugin is based on.

Distributed under GPL-2.0. See [LICENSE](LICENSE).

[Back to top](#ps3-ds45-compatibility)