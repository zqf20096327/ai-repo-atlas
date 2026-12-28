# aidget-ai/aidget

⭐ 17 · Rust · MIT · 推送 2026-11-09 · [GitHub](https://github.com/aidget-ai/aidget) · [官网](https://aidget-ai.github.io/widgets/) · 组织维护 · 中文 README

**让 AI Agent 用自然语言创建和管理桌面小组件**

aidget 是一个基于 Rust/Tauri 2 的跨平台桌面小组件管理器，支持 macOS、Windows 和 Linux。用户将其连接到已有的 AI Agent（如 ChatGPT、Claude、Grok Bot 等桌面 Agent），通过 MCP 服务与 Agent Skill 接入，用自然语言让 Agent 生成便签、天气、桌面宠物、股票跟踪等小组件。内置权限模型：小组件默认无任何能力，需在 config.json 中声明 script/storage/location 与网络白名单；不存储模型凭据，提示词与密钥不经 aidget 传递。提供 GitHub Releases 安装包与源码构建方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 服务与 Agent Skill 连接本地 Agent，MCP 兼容客户端可手动接入
- 小组件权限模型：默认空权限，声明式 script/storage/location 与 HTTPS origin 白名单
- 社区小组件需通过安全审查后安装
- 支持定时任务型小组件（如每 5 分钟查询股票）

## 适用场景

- 让 AI Agent 在桌面上生成个性化便签并跟踪当日任务
- 用自然语言复刻 macOS 天气小组件等桌面组件
- 创建桌面宠物、纪念日卡片等个性化桌面内容

## 场景标签

 · 领域:桌面工具/Agent 生态

## 证据(README 行号)

> L5: **Manage desktop widgets — the AI Agent way.**
> L25: If your desktop feels lifeless and you already use a desktop agent such as ChatGPT, Claude, or Grok Bot, aidget can
> L56: ### 2. Connect an agent

## 星数曲线

```mermaid
xychart-beta
    title "aidget-ai/aidget 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-14", "2026-12-26", "2026-12-28"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-11-29 15 → 2026-12-28 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `f91d53a07e84` · [字段定义](../../DATASET.md)*
