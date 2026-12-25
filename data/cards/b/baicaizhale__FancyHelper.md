# baicaizhale/FancyHelper

⭐ 60 · Java · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/baicaizhale/FancyHelper) · [官网](https://modrinth.com/plugin/fancyhelper) · 个人维护 · 中文 README

**Minecraft 服务器游戏内 AI 对话管理插件**

面向 Minecraft 服务器的 Java 插件（Spigot/Paper 1.18+，Java 17+），玩家在游戏内通过 /cli 与 AI 对话，AI 自动生成服务器指令并经确认后执行，免除翻文档、背指令。机制上采用 BYOK 接入 DeepSeek、OpenAI 兼容端点、Anthropic 协议端点与 Cloudflare Workers AI，提供普通/YOLO/SMART/Plan 四种对话模式与执行前确认；内置 LuckPerms、EssentialsX 等插件文档 Skill 与 Tavily/Metaso 联网搜索，支持 MCP 外部工具、文件读写、偏好记忆、会话恢复与自动更新。必需依赖 ProtocolLib。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 游戏内对话式服务器管理：AI 生成指令、确认后执行
- 四种对话模式与高危操作确认、防死循环拦截
- Skill 技能系统注入插件知识，支持在线市场安装
- MCP 客户端扩展外部工具，AI 读写配置文件

## 适用场景

- 不背指令也能管理服务器权限与配置
- 让 AI 代为执行复杂的多步服务器维护任务
- 给服务器玩家提供聊天式管理员体验

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: FancyHelper 就是来解决这个问题的。装好之后，你在游戏里直接跟 AI 说需求，比如"把 baicaizhale 设成管理员"，它会自己生成对应的指令，问你确认，然后执行。不用背指令，不用翻文档。
> L26: - **AI 自动生成指令** — BYOK（自带 API Key），支持 DeepSeek、OpenAI 兼容端点、Anthropic 协议端点和 CloudFlare Workers AI，默认提供商是 DeepSeek
> L45: |服务端|版本|Java|

## 星数曲线

```mermaid
xychart-beta
    title "baicaizhale/FancyHelper 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-23", "2026-12-25"]
    y-axis "stars" 59 --> 66
    line [65, 62, 61, 60, 61, 60, 60]
```

2026-11-26 65 → 2026-12-25 60（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1312d6110e2a` · [字段定义](../../DATASET.md)*
