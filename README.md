# RDP Connections

RDP Connections is an Omarchy Quattro bar widget for creating, editing, removing, and launching saved remote-desktop connections with the SDL FreeRDP client. It is designed for Hyprland multi-monitor fullscreen sessions.

## Use

Enable the plugin in Omarchy. Select **RDP** from the bar, then choose **Connect**, **New connection**, **Edit connection**, or **Remove connection**. The connection flow asks only for a server, user name, and password.

**Edit connection** additionally offers a display **Name**, a **Display** choice, a **Network** choice, and **Devices**.

**Display** has four modes, because "how many screens should Windows see" and "where should this session sit on my desktop" are different questions and cannot both be answered at once — a fullscreen session that spans several outputs cannot also live on one workspace.

| Mode | Behavior |
| --- | --- |
| **All monitors** | Spans every attached display. This is the default and the previous behavior. |
| **Specific monitors** | Spans a chosen set. Pick the screens one at a time — each pick appends to the list, and **Save this order** stores it; **Start over** clears it. The order matters: FreeRDP treats the first screen as the session's primary, so `DP-9` then `DP-11` is a different desktop from `DP-11` then `DP-9`. |
| **Workspace** | One screen, left on the workspace you choose. The session is moved there without following it, so you can switch away and come back with `SUPER`+*n*. Each row in the picker names the display its workspace rule currently pins it to. |
| **Current monitor** | One screen, whichever one has focus at launch. |

**Workspace** is the mode to reach for alongside a monitor-management plugin. It records no monitor identity at all: which physical panel workspace 5 is belongs entirely to Hyprland's `workspace_rule` pins, so rearranging displays by hand or through a plugin such as [hyprmoncfg](https://github.com/crmne/omarchy-hyprmoncfg) or Monitor Studio needs no change here. **Specific monitors** stays for the case a workspace cannot express: a guest that should see more than one display.

**Network** sets FreeRDP's connection type. **Auto** is the default and the same thing FreeRDP does on its own: it measures the link during the handshake and adapts as it goes. **LAN** pins the profile instead — every desktop effect stays on and the probing stops — which suits a host on the same wire and hurts over a VPN or anything whose bandwidth moves. **Broadband**, **WAN**, and **Modem** pin the correspondingly leaner profiles.

**Devices** switches local devices through to the session, per connection: **Smartcard** (on by default) and **Printer** (off by default; when on, every local CUPS printer appears in Windows). Select a row to toggle it.

Display scaling is applied automatically. RDP only carries three scale factors, so the Hyprland scale of the session's primary screen — the first saved monitor, the workspace's own screen, or the focused one when the connection spans everything — is snapped to 100%, 140%, or 180%.

Monitors are chosen by connector name (`DP-11`) and stored by description (`Dell Inc. DELL U3824DW 1N337B4`). Neither of the shorter names is durable: the numeric ids that `sdl-freerdp3 /list:monitor` prints are SDL display indices that shift whenever a display is plugged, unplugged, or redocked, and connector names are handed out in DisplayPort enumeration order, so two identical panels can trade names across a replug and quietly send a saved connection to the wrong screen. The description carries the model and serial, and is resolved to whatever id is correct at connect time. Connections saved by an earlier version are upgraded to descriptions on first run; a connector name left behind because that display was absent keeps working indefinitely.

A saved screen that is not attached is skipped with a notification, and a connection whose screens are all absent falls back to spanning everything.

Monitor layouts at negative coordinates are supported. Hyprland allows them, and monitor-management plugins that center an arrangement around a disabled panel routinely produce them.

## Keybinding

The bar button is not the only way in. The widget registers a Hyprland-callable IPC method, so a key can open the manager without reaching for the bar.

**No key is bound until you ask for one.** That is the convention, not caution: no Omarchy shell plugin ships a keybinding. Twenty of the built-ins expose an IPC method a key *could* call, and every key that actually calls one is declared in Omarchy's own defaults — `SUPER + CTRL + A` for audio, `B` for bluetooth, `D` for display, `W` for network, `P` for power. A plugin that claimed a global chord by itself would shadow whatever you already had on that key, with nothing on screen to say which plugin did it.

### From the menu

Choose **Keybinding** at the bottom of the RDP menu. Its subtext shows the current binding, or `not set`.

```
Keybinding (not set)
  SUPER + R              free
  SUPER + SHIFT + R      free
  SUPER + ALT + R        free
  Type a combination     any modifiers plus one key
```

Candidates are offered rather than typed because Omarchy's input prompt is a text field and cannot capture a chord — making typing the only route would mean learning Hyprland's exact spelling to do the most common thing. All three suggestions are unbound in a stock Omarchy install: the reminder bindings take `SUPER + CTRL + R` and its `SHIFT` and `ALT` variants, but the plain `SUPER + R` family is free.

Each row says what already owns that chord, read from `omarchy menu keybindings --print` — the only source that sees Omarchy's defaults, the preinstalled app bindings and your own overrides together. A chord something else already owns is refused rather than written, because Hyprland lets a later binding win silently, which would take the key away from whatever you had there with no indication.

**Type a combination** accepts any spelling — `super+r`, `SUPER R`, `Super + Ctrl + r` all resolve to the same chord — and rejects anything that is not modifiers plus one key. Once written, Hyprland is asked to reload and then asked whether the chord is actually bound; if it would not take it, the file goes back exactly as it was rather than being left holding a binding that does nothing.

**Remove the keybinding** appears once one is set, and takes the block back out.

### By hand

The menu writes nothing you could not write yourself. In `~/.config/hypr/bindings.lua`:

```lua
o.bind("SUPER + R", "RDP connections", "omarchy-shell io.github.mdelgert.rdp-connections open")
```

Save the file and `hyprctl reload config-only` to apply it without re-applying your monitor layout. To check a key first:

```bash
omarchy menu keybindings --print        # every binding, with descriptions
hyprctl binds -j | jq -r '.[] | "\(.modmask) \(.key)"'
```

Bind the IPC call, not the script. Running `scripts/rdp-menu` directly from a keybinding starts the manager with no channel back to the bar widget, and the masked password field lives in that widget — so **New connection** and **Password** would prompt with nothing able to answer. Going through `omarchy-shell` runs the menu as the widget's own child process, exactly as the bar button does.

Two things follow from the handler living in the bar widget. The widget has to be enabled and present on a bar for the call to resolve; if it is not, `omarchy-shell` reports `Target not found`. And only one menu ever opens: a bar surface exists per monitor, so the handler is registered once per screen and the shell dispatches to one of them, and pressing the key again while a menu is already up does nothing rather than stacking a second one.

## Screenshots

The RDP entry appears in the right side of the Omarchy bar.

![RDP entry in the Omarchy bar](docs/images/bar-button.png)

Selecting it opens the connection menu.

![RDP connection menu](docs/images/menu.png)

Creating a connection collects the server and user name, followed by a masked password field.

| Server | User name |
| --- | --- |
| ![Server field](docs/images/new-server.png) | ![User name field](docs/images/new-username.png) |

![Masked password field](docs/images/new-password.png)

The saved confirmation does not include the connection host.

![Saved connection confirmation](docs/images/saved.png)

Existing connections can be selected for connection or editing.

| Connect | Edit |
| --- | --- |
| ![Connection selection](docs/images/connect.png) | ![Connection edit selection](docs/images/edit.png) |

Removing a connection starts with a confirmation screen.

![Connection removal confirmation](docs/images/remove.png)

The host names shown in these screenshots are documentation-only examples.

## Requirements

This plugin requires Omarchy Quattro, a Hyprland session, FreeRDP 3 with the SDL client, Secret Service support, `jq`, desktop notifications, and the standard user-session utilities supplied by Omarchy. Install these prerequisites using your distribution's normal software-management method before enabling the plugin.

The plugin does not fetch, build, or add software. It operates only within the signed-in user's graphical session.

## Installation

In Omarchy's plugin manager, add this repository and enable **RDP Connections**:

https://github.com/mdelgert/omarchy-rdp-connections

## Data handling

The connection password is stored in the user's Secret Service keyring. The server, user name, display name, display choice, network type, and device toggles are stored as configuration in `$XDG_STATE_HOME/omarchy-rdp-connections/connections.json`, an owner-only file in an owner-only directory, keyed by the same opaque identifier used for the keyring entry.

That line is drawn deliberately. While a session is unlocked, the Secret Service is readable over D-Bus by any process running as the user, which is the same exposure as an owner-only file — so the keyring only earns its cost for the one value whose disclosure at rest cannot be undone. This is the split Remmina, `mstsc`, and `ssh_config` all make: identity and configuration in config, authentication material in the keyring. A consequence worth having is that the connection list still renders, and can still be edited or removed, while the keyring is locked; only connecting needs an unlock.

Installations created by an earlier version, which kept the server and user name in the keyring, are upgraded in place the first time the menu is opened with the keyring unlocked. The old keyring fields are cleared only after the values have been read back out of the index.

The keybinding is the one thing the plugin writes outside its own state directory, and only when asked for it from the **Keybinding** menu. It goes into `~/.config/hypr/bindings.lua` — the file Omarchy reserves for user overrides — inside a delimited block that follows the convention already used there by `omarchy-recipes`:

```lua
-- >>> rdp-connections: keybinding
o.bind("SUPER + R", "RDP connections", "omarchy-shell io.github.mdelgert.rdp-connections open")
-- <<< rdp-connections: keybinding
```

Nothing outside those two lines is ever rewritten, so the rest of the file — and any other tool's block in it — survives byte for byte, and setting a binding and then removing it returns the file to exactly the bytes it started with. The replacement goes through a temporary file in the same directory, so an interrupted write cannot leave a half-written bindings file behind. There is deliberately no timestamped backup copy: it would protect nothing the delimiters do not already protect, and those copies accumulate in `~/.config/hypr` until someone prunes them by hand. A block that has been hand-edited into an unmatched state is reported and left alone rather than guessed at. No other Hyprland, Omarchy, shell, or bar configuration file is touched.

The RDP client is configured for the working multi-monitor connection profile, including fullscreen, the selected monitors, audio, microphone, clipboard, camera, the H.264 4:4:4 graphics pipeline, and certificate-ignore behavior. The keyboard is grabbed for the duration of the session, which is FreeRDP's default: Hyprland's own bindings are suppressed while the session has focus, so `SUPER` and friends reach Windows instead of the host. Move focus to another window, or press `Ctrl+Alt+Enter`, to get them back. Certificate-ignore behavior bypasses server-certificate validation; connect only to hosts you trust.

## Removal

Remove every saved connection from the RDP menu first if its keyring entry and its stored configuration should also be deleted. Then remove **RDP Connections** through Omarchy's plugin manager.

If a keybinding was set, take it out from **Keybinding → Remove the keybinding** before uninstalling, or delete the delimited block from `~/.config/hypr/bindings.lua` afterwards. Left behind, it keeps a global chord bound to an IPC target that no longer answers — the key silently stops working and nothing says why. `scripts/dev-uninstall` removes the block for you.

## License

MIT
