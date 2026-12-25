# heyhuynhgiabuu/pot

⭐ 23 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/heyhuynhgiabuu/pot) · 个人维护

**自托管的个人 AI bot 团队，每个 bot 运行在独立 Linux micro-VM 中**

自托管应用：在本地机器上运行多个个人 AI bot，每个 bot 拥有独立角色、记忆、对话、工作区和隔离的 Gondolin micro-VM。提供浏览器聊天界面（PWA 支持手机）、自然语言定时任务、文件库、应用连接（Todoist/Notion/Gmail 等）、密码保险库、内置无头浏览器、语音输入与双向实时语音、按模型计费追踪与支出上限。安全机制包括 VM 出网白名单、操作审批与不可信内容隔离。当前为 v0.1.0 Public Preview，MIT 许可，UI 支持英文与越南语。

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

- 每个 bot 一个隔离 Gondolin micro-VM，仅挂载自身 workspace，出网默认为空白名单
- 连接 Todoist/Notion/Linear/Gmail/Google 系列及自定义 MCP 服务器，写操作需逐次审批
- 本地 whisper-cli 语音转录，及 OpenAI Realtime / Gemini Live 双向实时语音
- 按天/bot/模型追踪支出，支持月度与每 bot 周支出上限

## 适用场景

- 在本机自托管一组有不同角色分工的个人 AI bot
- 让 bot 代为操作浏览器登录、读写在线应用并逐次审批
- 设定每日定时任务并收集 Markdown 结果报告
- 通过手机 PWA 远程与 bot 对话并接收推送

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A self-hosted team of personal AI bots, each running in its own Linux micro-VM.**
> L5: Every bot has its own role, memory, conversation, workspace, and isolated Gondolin Linux VM. You run Pot on your own
> L69: - **Bots & team.** Create bots from scratch, from a template file, or from **5 starter presets**; rename, pin, hide

## 星数曲线

```mermaid
xychart-beta
    title "heyhuynhgiabuu/pot 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 24
    line [5, 7, 8, 9, 10, 22, 23, 23]
```

2026-12-10 5 → 2026-12-25 23（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2d33422413fe` · [字段定义](../../DATASET.md)*
