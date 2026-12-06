# Gravity Defied — iPod Classic 6G (Rockbox)

A port of the classic 2D motorcycle‑trials game **Gravity Defied** to the
**iPod Classic 6th gen**, running as a [Rockbox](https://www.rockbox.org/)
plugin. Tilt the bike, keep your balance over the hills, and beat the clock —
with your music still playing underneath.

**Version 1.1** · leagues & bikes (100–325cc) · per‑track best times · custom
track packs ("Mods") · animated menu demo.

---

> ### ⚠️ Read first
> - **iPod Classic 6th gen only.** Built and tested only on the iPod Classic
>   6G. Other iPods/players are not supported.
> - **Stable Rockbox 4.0 required.** The game file is built for the **stable
>   Rockbox 4.0** release. A Rockbox plugin only runs on the Rockbox version it
>   was made for, so if the game shows *"incompatible version"*, install
>   Rockbox 4.0. Other/older Rockbox versions will not run it.
> - **Unofficial fan port.** Not affiliated with or endorsed by Codebrew
>   Software. "Gravity Defied", the original game and its brand belong to their
>   respective owners. Non‑commercial hobby project. Rights holder? Open an
>   issue and it will be taken down.

---

## Install (just copy files — no terminal needed)

You need **stable Rockbox 4.0** installed on your iPod Classic 6G first.

1. **Download** `Gravity-Defied-v1.1-ipod6g.zip` from the
   [**Releases**](../../releases) page and unzip it.
2. **Connect the iPod** to your computer (it appears as a USB drive) and open
   the folder **`.rockbox/rocks/games/`** on it.
   *(The `.rockbox` folder may be hidden — turn on “show hidden files”.)*
3. **Copy two items** into that `games/` folder:
   - the game file **`Gravity Defied.rock`**
   - the whole **`gravity`** folder (the game's graphics and levels).
4. **Eject** the iPod. On the player open
   **Files → .rockbox → rocks → games → Gravity Defied** (or find it in the
   Games list).

Done. Progress, settings and best times save automatically.

## Controls

| Action | Button |
|---|---|
| Accelerate | **SELECT** (centre) |
| Brake / reverse | **PLAY** |
| Lean back / forward | **LEFT / RIGHT**, or the clickwheel |
| Menus | clickwheel, centre = select, **MENU** = back/pause |

The clickwheel scheme (lean + gas / lean only / off) is configurable in
**Options**.

## Extra tracks (Mods)

The community has thousands of custom tracks. To add them:

1. Download `.mrg` level packs from **<https://gdmod.ru/tracks>** or
   **<https://gdtr.net/levels/>**.
2. Drop the `.mrg` files into **`.rockbox/rocks/games/gravity/mods/`** on the
   iPod.
3. They show up in the game under the **Mods** menu.

*(Those are third‑party community sites, not affiliated with this port. No track
packs are bundled here — download the ones you want.)*

## Credits

- Original game: **Codebrew Software** (all rights reserved to them).
- Based on the C++ reimplementation
  **[rgimad/gravity_defied_cpp](https://github.com/rgimad/gravity_defied_cpp)**.
- Physics / level‑format reference from the Android remake
  **[evgenyzinoviev/gravitydefied](https://github.com/evgenyzinoviev/gravitydefied)**.
- Rockbox plugin port, menus, leagues, controls and build glue: this
  repository. See [`CREDITS.md`](CREDITS.md).

## License

GPL‑v2 (see [`LICENSE`](LICENSE)) — covers the **code** only, not the original
game's assets, level data, name or brand.

<sub>Building from source (developers): see
[`rockbox-integration/INSTALL.md`](rockbox-integration/INSTALL.md).</sub>
