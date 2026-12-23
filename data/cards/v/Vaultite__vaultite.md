# Vaultite/vaultite

⭐ 292 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Vaultite/vaultite) · [官网](https://vaultite.com) · 个人维护

**本地 Markdown 知识库，让用户与 AI agent 共同读写维护**

以纯 Markdown 文件夹为存储的本地知识库应用，提供编辑器、双链、知识图谱与插件系统，兼容 Obsidian vault 及其部分社区插件。面向用户与其 AI agent 共同使用：通过 vau CLI、MCP 与 HTTP 提供统一操作接口，供 Claude Code、Codex 等 agent 在内置终端或外部接入读写笔记。桌面端支持 macOS/Windows/Linux，另有 Docker 镜像与无 Docker 的服务器部署方式；无账号体系，数据留在本地或私有网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Markdown 文件存储，无数据库，可用 git/iCloud 同步并与其他编辑器互通
- 为 agent 提供统一操作集：vau CLI、MCP 与 HTTP，支持 Claude Code、Codex 等 MCP 客户端
- 全插件化架构（含文件树本身），热重载，可在 vault 内自写插件
- 提供 Docker 镜像（linux/amd64 与 arm64）与 systemd/launchd 服务化部署方式

## 适用场景

- 用 Markdown 管理个人笔记、人际记录与健康日志
- 让 Claude Code 等 agent 代为记录和查询知识库内容
- 在家庭服务器或 VPS 上自托管，通过浏览器或手机访问

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L20: A second brain for you and your AI: a folder of Markdown files (your vault) you both write in, which Vaultite draws
> L27: - **Made for agents.** Claude Code, Codex and any MCP client share one set of operations (the `vau` CLI, MCP, HTTP)

## 星数曲线

```mermaid
xychart-beta
    title "Vaultite/vaultite 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 207 --> 299
    line [214, 231, 245, 249, 251, 252, 254, 256, 257, 258, 261, 263, 271, 273, 274, 276, 279, 281, 284, 285, 288, 291, 292, 292]
```

2026-11-24 214 → 2026-12-23 292（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `59557493ccae` · [字段定义](../../DATASET.md)*
