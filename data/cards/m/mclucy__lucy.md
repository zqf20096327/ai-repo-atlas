# mclucy/lucy

⭐ 58 · Go · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/mclucy/lucy) · [官网](https://lucy.lc/docs) · 个人维护 · 中文 README

**Minecraft 服务器的声明式包管理器：CLI 安装管理模组与核心**

面向 Minecraft 服务器管理者的 CLI 包管理器：通过 lucy.yaml 声明服务器配置，用 lockfile 记录满足需求的精确工件，可按锁重建任意复杂度的服务器。支持 Fabric/Quilt/Forge/NeoForge/MCDReforged/Bukkit 系生态及其组合，从 Modrinth、CurseForge 等来源抓取元数据与工件，提供 create/init/add/remove/install/search 等命令。另设 Agent Support 章节，声明 agents 安装后即可直接使用 lucy 而无需配置 MCP。项目处于 pre-beta，API 与 schema 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 声明式 lucy.yaml + lucy-lock.yaml，按锁精确重建服务器
- 支持 6 类模组/插件生态及其组合，搜索聚合 Modrinth、CurseForge、Hangar、Spiget、MCDReforged 目录
- Agent Support：agents 无需 MCP 配置即可直接调用 CLI
- 提供 curl 脚本、Homebrew、Nix flake、Docker 镜像、Releases 二进制等多种分发

## 适用场景

- 用声明式清单和锁文件管理服务器的模组与插件依赖
- 按 lockfile 在新机器上重建现有服务器环境
- 搜索并安装来自 Modrinth 与 CurseForge 的包

## 场景标签

 · 领域:游戏/开发运维工具

## 证据(README 行号)

> L5: **The package manager for Minecraft servers.**
> L17: Lucy brings modern package management experience to Minecraft servers. Define and manage your server with simple an
> L81: We treat agents as serious as we treat our human users. Agents can use lucy efficently and smoothly. You don't even

## 星数曲线

```mermaid
xychart-beta
    title "mclucy/lucy 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-27", "2026-11-30"]
    y-axis "stars" 49 --> 59
    line [51, 52, 53, 50, 54, 55, 56, 57, 58, 58]
```

2026-10-28 51 → 2026-11-30 58（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `368b9827d885` · [字段定义](../../DATASET.md)*
