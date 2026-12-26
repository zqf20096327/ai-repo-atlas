# heyhuynhgiabuu/pot

⭐ 23 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/heyhuynhgiabuu/pot) · 个人维护

**自托管的个人 AI 机器人团队，每个运行在独立 micro-VM 中**

在自有机器上运行的开源自托管平台：每个机器人拥有独立角色、记忆、对话、工作区与 Gondolin Linux micro-VM，通过浏览器（桌面或手机 PWA）与机器人对话。提供 5 种预设模板、机器人间协作群聊、每周记忆清理、自然语言定时任务、写入/外发审批、Vault 凭据管理、无头浏览器、语音听写与实时双向语音、应用连接（Todoist/Notion/Gmail 等）与 MCP 自定义服务器。当前为 v0.1.6 Public Preview，UI 支持英语与越南语，暂不支持 Windows 原生运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个机器人独立 micro-VM 隔离，仅挂载自身工作区目录
- 16 个工具上限：沙箱编码工具、服务器核心工具与上下文门控工具
- 自定义 OpenAI/Anthropic 兼容端点接入，含模型发现与上下文窗口覆盖
- 外发网络默认空白名单、非 GET/HEAD 发送需审批、凭据不进入模型与 VM

## 适用场景

- 在自己机器上托管多个分工不同的个人 AI 助手
- 让机器人定时执行后台任务并在静音时段外暂存通知
- 隔离环境下运行可浏览网页、操作应用的 bot 并控制外发

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A self-hosted team of personal AI bots, each running in its own Linux micro-VM.**
> L5: Every bot has its own role, memory, conversation, workspace, and isolated Gondolin Linux VM. You run Pot on your own
> L69: - **Bots & team.** Create bots from scratch, from a template file, or from **5 starter presets**; rename, pin, hide

## 星数曲线

```mermaid
xychart-beta
    title "heyhuynhgiabuu/pot 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 24
    line [5, 7, 8, 9, 10, 22, 23, 23]
```

2026-12-10 5 → 2026-12-26 23（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8b788f5173df` · [字段定义](../../DATASET.md)*
