# MaceKill Legacy Archive

> 中文文档 / Chinese: [README.zh-CN.md](README.zh-CN.md)

Archived builds of the MaceKill family, kept for anyone who needs to roll back or reproduce an old setup. **Nothing here is maintained**; the current versions live in the individual repositories.

| Mod | Repository | Archived versions |
|---|---|---|
| MaceKill | [zsdefG/macekill](https://github.com/zsdefG/macekill) | 1.14.1, 1.14.3, 2.0.0 - 2.0.13 |
| MaceAura | [zsdefG/maceaura](https://github.com/zsdefG/maceaura) | 1.9.3 - 1.9.5, 2.0.0 - 2.0.23 |
| MaceTarget | [zsdefG/macetarget](https://github.com/zsdefG/macetarget) | 1.0.0, 1.0.1 |
| MaceGUI | [zsdefG/macegui](https://github.com/zsdefG/macegui) | 1.0.0, 1.0.1 |

## Compatibility notes

- `macekill 1.14.x` - the standalone era before the add-on split; no add-on API.
- `macekill 2.0.x` - host builds. Add-ons require the host version listed in their own `fabric.mod.json`.
- `maceaura 1.9.x` - standalone combat mod from before the split; do **not** combine with `macekill 2.x`.
- `maceaura 2.0.x` - MaceKill add-on. The Target module was part of MaceAura until 2.0.22 and moved to `macetarget` afterwards.
- `macetarget` / `macegui` - first released with the 2.0 add-on split.

## Install

1. Put **one** jar per mod into `.minecraft/mods`;
2. remove any other version of the same mod (do not stack `maceaura 2.0.x` with `maceaura 1.9.x`);
3. keep `macekill` matching the requirement in the add-on's `fabric.mod.json`.

## Downloads

- Individual jars: `jars/` in this repository.
- One bundle: the `legacy-*` release asset.
- `SHA256SUMS` lists every archived jar.

## License

MaceKill derives from LiquidBounce (CCBlueX) and is GPL-3.0; the add-ons are MIT. The archived jars keep their original license.
