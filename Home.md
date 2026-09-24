# SecureCC

Diamond-tier secure upgrades for [CC:Tweaked](https://github.com/cc-tweaked/CC-Tweaked)
computers, turtles, and monitors — plus [Plethora](https://github.com/SquidDev/plethora)
peripherals — on **Minecraft 1.12.2** (Forge).

## Getting started

1. Install CC:Tweaked 1.89.2 (add Plethora 1.2.3 for the manipulator / neural interface).
2. Drop the SecureCC jar into your `mods` folder.
3. Craft an upgrade the CC:Tweaked way: advanced device in the center, diamond
   block above it, loose diamonds in the other seven slots. NBT (computer ID,
   turtle upgrades/fuel) survives the upgrade.
4. Whoever places the block becomes its **owner**. Shift-right-click it (or use
   a Security Key) to open the management screen.

## Security model

- **Owner-only by default.** Only the owner — or friends and PIN holders the
  owner authorizes — can use a secure device.
- **Per-machine offline policy.** Each block decides what happens when the owner
  is offline: Stay Running, Lock, PIN Access, Friend Access, or Shutdown.
- **Invisible to outsiders.** Vanilla computers, turtles, and wired modems
  cannot `peripheral.wrap` secure devices at all, and a secure modem only ever
  talks to the owner's own cable network.
- **PINs are salted hashes**, never plaintext, and wrong guesses are throttled.

## Blocks & items

| Block / Item | What it does |
|---|---|
| Secure Computer | Advanced computer + access control |
| Secure Turtle | Advanced turtle + access control (diamond-styled) |
| Secure Monitor | Touchscreen monitor, merges into multi-block screens |
| Secure Manipulator | Plethora manipulator + access control |
| Secure Cable | Links your secure devices into a private wired network |
| Secure Modem | `getNamesRemote` / `callRemote` against peripherals on your cable network |
| Secure Neural Interface | Owner/friend/PIN-gated neural interface, for you or your mobs |
| Security Key | Opens the management screen on any secure block or worn neural interface |

## Management

Shift-right-click a secure block (or right-click it with the Security Key) for
the **Friends / PIN / Policy** tabs. Everything is verified server-side. The
`/securecc` command covers the same ground from chat.

## Links

- Source: https://github.com/mikehammack/securecc
- Issues: https://github.com/mikehammack/securecc/issues