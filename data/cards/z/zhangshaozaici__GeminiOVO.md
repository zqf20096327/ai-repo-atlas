# zhangshaozaici/GeminiOVO

⭐ 3 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/zhangshaozaici/GeminiOVO) · 个人维护 · 中文 README

**让 MCP Agent 以玩家身份进入原版 Minecraft 生存**

一个本地 stdio MCP 服务器（Node.js 后台进程），把 Minecraft Java 1.20.1 以工具形式暴露给宿主 AI 客户端：Agent 通过 MCP 调用实现采矿合成、模板建造、寻路保命、箱子农牧与记忆聊天等生存任务。基于 mineflayer 连接游戏协议，无需装模组，推理复用宿主客户端的模型额度，不另配 API 密钥。限制：仅支持 1.20.1 版本，只支持本地 stdio MCP 客户端，默认单端口同时只允许一个客户端控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 工具覆盖采矿、合成、建造、寻路、农牧与战斗等生存动作
- 内置剧本把高频动作留在本地执行，README 实测 Token 消耗与延迟数据
- 支持 Codex/Claude Code/Cursor/Claude Desktop/Antigravity 一行命令注册
- 自定义人设文件与多主人绑定，配置保存在 ~/.gemini-ovo

## 适用场景

- 让 AI 客户端里的 Agent 陪我下矿、盖房、种田
- 给生存服务器加一个不需装模组的 AI 队友
- 在原版客户端上体验具身 Agent 任务执行

## 场景标签

 · 领域:游戏/Agent 工具

## 证据(README 行号)

> L14: GeminiOVO 让你正在用的 AI 客户端以另一名玩家的身份进入 **Minecraft Java 1.20.1**。它能跟你下矿、做工具、盖房，也能用游戏聊天回话。原版客户端和服务端就能玩，推理用现有 AI 客户端的额度，无
> L138:   Agent["你的 AI 客户端"] <-->|"MCP"| Daemon["本地后台进程"]

## 星数曲线

```mermaid
xychart-beta
    title "zhangshaozaici/GeminiOVO 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `11b4ebdbeb0a` · [字段定义](../../DATASET.md)*
