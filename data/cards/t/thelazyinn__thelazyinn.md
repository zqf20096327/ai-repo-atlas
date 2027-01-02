# thelazyinn/thelazyinn

⭐ 7 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/thelazyinn/thelazyinn) · [官网](https://thelazyinn.app) · 个人维护

**本地优先的 AI 角色扮演与故事创作应用，覆盖桌面/安卓/Web**

面向角色扮演与互动故事写作者的开源应用：提供 Bubbles/Novel/Tavern Script 三种布局与 8 套主题，支持分支故事、任意消息回滚（本地 SQLite 存储）、角色卡导入（V1/V2/V3 PNG & JSON）与 lorebook 管理。AI 部分接入 9 个云服务商与 3 个本地服务器（Ollama/LM Studio/KoboldCpp），支持任意 OpenAI 风格端点，API key 加密存于本地并通过 9 项权限的沙箱机制隔离插件。通过安装包分发（未签名，含 Gatekeeper/SmartScreen 说明），源码构建需 Node 22+ 与 pnpm 10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先，无账号无遥测，数据存于本地 SQLite，备份为 .zip
- 内置 9 个云服务商与 3 个本地模型服务器接入
- 沙箱化插件系统：9 项权限、token 上限、typed AI 工具调用（MIT SDK）
- 分支故事与完整状态回滚，支持 SillyTavern 角色卡/预设迁移

## 适用场景

- 用自有 API key 或本地模型进行角色扮演对话
- 在桌面、安卓与网页间同步并备份故事数据
- 编写沙箱插件扩展故事玩法（骰子、状态追踪、lorebook）
- 从 SillyTavern 迁移角色卡与预设

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: A free, open-source, local-first app for roleplay and storytelling with AI — running on **Desktop** (macOS & Windows
> L29: - **100% local-first & bring your own key** — No login wall, no cloud database, no subscription markup, no telemetr
> L68: - **Built-in cloud services (9):** OpenRouter, OpenAI, Anthropic, Google Gemini, DeepSeek, Mistral, Groq, Together,

## 星数曲线

```mermaid
xychart-beta
    title "thelazyinn/thelazyinn 星数(近 3 点)"
    x-axis ["2026-12-20", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 8
    line [5, 7, 7]
```

2026-12-20 5 → 2027-01-02 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fa1aff67d41b` · [字段定义](../../DATASET.md)*
