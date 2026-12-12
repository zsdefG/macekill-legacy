# MaceKill 旧版本合集

MaceKill 家族的历史构建，供回滚或复现旧环境使用。**这里的内容不再维护**，当前版本请看各自的仓库。

| 模组 | 仓库 | 归档版本 |
|---|---|---|
| MaceKill | [zsdefG/macekill](https://github.com/zsdefG/macekill) | 1.14.1、1.14.3、2.0.0 – 2.0.13 |
| MaceAura | [zsdefG/maceaura](https://github.com/zsdefG/maceaura) | 1.9.3 – 1.9.5、2.0.0 – 2.0.23 |
| MaceTarget | [zsdefG/macetarget](https://github.com/zsdefG/macetarget) | 1.0.0、1.0.1 |
| MaceGUI | [zsdefG/macegui](https://github.com/zsdefG/macegui) | 1.0.0、1.0.1 |

## 兼容性

- `macekill 1.14.x`：插件拆分之前的独立版本，没有插件 API。
- `macekill 2.0.x`：宿主版本；插件对宿主的最低要求写在各自 `fabric.mod.json`。
- `maceaura 1.9.x`：拆分前的独立战斗模组，**不要**与 `macekill 2.x` 混装。
- `maceaura 2.0.x`：MaceKill 插件；Target 模块在 2.0.22 之前内置，之后拆到 `macetarget`。
- `macetarget` / `macegui`：随 2.0 拆分首次发布。

## 安装

1. 每个模组只放**一个** jar 到 `.minecraft/mods`；
2. 删除同模组的其它版本（不要把 `maceaura 2.0.x` 和 `1.9.x` 叠放）；
3. 宿主 `macekill` 必须满足插件 `fabric.mod.json` 里的版本要求。

## 下载

- 单独 jar：仓库 `jars/` 目录；
- 打包合集：`legacy-*` Release 附件；
- `SHA256SUMS` 列出所有归档 jar 的校验值。

## 许可证

MaceKill 源自 LiquidBounce（CCBlueX），GPL-3.0；插件为 MIT。归档 jar 保留各自原始许可证。
