# mclucy/lucy

⭐ 59 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/mclucy/lucy) · [官网](https://lucy.lc/docs) · 组织维护 · 中文 README

**Minecraft 服务器的声明式包管理器 CLI**

用包管理器的工作方式管理 Minecraft 服务器：以 lucy.yaml 声明服务器配置，lucy-lock.yaml 锁定确切工件，可据锁文件复现任意复杂的服务器。支持 Fabric、Forge、NeoForge、Quilt、Bukkit/Spigot/Paper、MCDReforged 等生态及其组合，从 Modrinth、CurseForge 等源获取元数据与工件，提供 create/init/add/remove/install/upgrade/search 等子命令。项目处于 pre-beta 阶段，API 与 schema 可能变动。README 设 Agent Support 一节，说明 agent 可直接使用 lucy 而无需配置 MCP 服务器或技能。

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

- 声明式 manifest + lockfile，可复现服务器搭建
- 支持 Fabric/Forge/NeoForge/Quilt/Bukkit/MCDReforged 等多生态组合
- 从 Modrinth、CurseForge、Hangar、Spiget 等源检索与解析依赖闭包
- 设计上支持 agent 直接调用，无需 MCP 服务器配置

## 适用场景

- 用声明式配置一键创建并安装 Minecraft 服务器
- 迁移或重建已有服务器并锁定确切版本
- 让 AI agent 通过 CLI 帮忙搭建服务器

## 场景标签

 · 领域:游戏/开发者工具

## 证据(README 行号)

> L5: **The package manager for Minecraft servers.**
> L17: Lucy brings modern package management experience to Minecraft servers. Define and manage your server with simple an
> L79: ## Agent Support

## 星数曲线

```mermaid
xychart-beta
    title "mclucy/lucy 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-27", "2026-12-04", "2026-12-11"]
    y-axis "stars" 53 --> 60
    line [54, 55, 56, 57, 58, 59, 59]
```

2026-11-12 54 → 2026-12-11 59（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1471c00874a9` · [字段定义](../../DATASET.md)*
