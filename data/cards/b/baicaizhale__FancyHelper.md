# baicaizhale/FancyHelper

⭐ 61 · Java · GPL-3.0 · 推送 2026-11-21 · [GitHub](https://github.com/baicaizhale/FancyHelper) · [官网](https://modrinth.com/plugin/fancyhelper) · 个人维护 · 中文 README

**给 Minecraft 服务器管理员的对话式 AI 指令生成插件**

运行在 Spigot/Paper 1.18+ 服务端的 Java 插件，玩家在游戏内用 `/cli` 进入对话模式，用自然语言描述需求，由 AI 生成服务器指令，经确认后执行。提供普通/YOLO/SMART/Plan 四种确认策略、执行反馈重试、防重复调用拦截；内置 LuckPerms 等插件文档的 Skill 系统、网页抓取、MCP 客户端接入外部工具、会话持久化恢复与自动更新。默认走免密钥中转 FancyConsole，也可自配 OpenAI 兼容端点密钥；ProtocolLib 为必需依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种对话模式：普通逐条确认 / YOLO 自动执行 / SMART 自判 / Plan 先规划
- Skill 技能系统：markdown 注入插件使用知识，支持在线市场安装更新
- MCP 客户端连接外部工具服务器，扩展 AI 可调用工具
- AI 偏好记忆、待办清单与 `/cli resume` 会话恢复

## 适用场景

- 游戏内用自然语言完成权限调整、配置修改等服务器管理操作
- 让 AI 结合插件文档回答并执行 LuckPerms/EssentialsX 相关配置
- 用 Plan 模式让 AI 先规划再执行复杂的多步任务
- 通过 MCP 接入自有外部工具扩展 AI 能力

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L20: FancyHelper 就是来解决这个问题的。装好之后，你在游戏里直接跟 AI 说需求，比如"把 baicaizhale 设成管理员"，它会自己生成对应的指令，问你确认，然后执行。不用背指令，不用翻文档。
> L24: - **聊天式管理** — 输入 `/cli` 进入对话模式，像跟真人管理员聊天一样管服务器
> L27: - **四种对话模式** — **普通**模式每条指令都确认；**YOLO** 模式同意协议后自动执行，但 `op`、`ban`、`stop` 等高危操作仍会确认；**SMART** 模式由 AI 结合上下文自判要不要先问你，明确

## 星数曲线

```mermaid
xychart-beta
    title "baicaizhale/FancyHelper 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 60 --> 67
    line [64, 61, 62, 63, 64, 66, 65, 62, 61, 61]
```

2026-11-02 64 → 2026-12-05 61（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d82135ab7ce7` · [字段定义](../../DATASET.md)*
