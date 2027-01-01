# Doxahq/doxa

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Doxahq/doxa) · [官网](https://doxa.so) · 组织维护

**面向 AI agent 的文档平台：Doxabot 从代码生成并同步文档**

文档托管平台：Doxabot 从代码仓库生成文档，每次合并后读取 diff 重写受影响页面，保持文档与代码同步。AI agent 通过 MCP 服务器（Streamable HTTP + OAuth）读取、编辑、分支、预览和发布文档，agent 在 agent-* 分支上工作，发布需人工批准。文档以纯 MDX 文件存储，可随时导出。提供 doxa.so 云服务和从本仓库自托管两种运行方式，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Doxabot 从代码仓库生成首版文档，合并后按 diff 增量重写
- agent 经 MCP 获得读、写、分支、预览、发布权限，发布需人工批准
- agent 自助注册流程：无需在聊天中粘贴 token，用户确认 6 位码即可
- 文档为纯 MDX 文件，可随时导出；支持云服务或自托管

## 适用场景

- 为代码仓库自动生成并持续同步文档站点
- 让 Claude Code/Cursor 等 agent 直接编辑文档并走分支审批流程
- 自托管一套完整的文档平台

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5:  The agent-native documentation platform.
> L23: - **What is new:** agents are first-class users. Doxabot writes the docs. Your own agent (Claude Code, Cursor, Code
> L37: Most docs platforms started as editors for people and added AI later: a writing assistant, a chat box, an MCP serve

## 星数曲线

```mermaid
xychart-beta
    title "Doxahq/doxa 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 24
    line [5, 6, 9, 10, 12, 15, 16, 17, 20, 21, 22, 23, 23]
```

2026-12-01 5 → 2027-01-01 23（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `fd1de9047647` · [字段定义](../../DATASET.md)*
