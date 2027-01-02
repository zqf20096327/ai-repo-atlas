# apvcode/Termux-Dev

⭐ 52 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/apvcode/Termux-Dev) · 个人维护

**跨 CLI/Termux、桌面与 Android 的 AI 编码代理与工作区**

面向开发者的终端优先 AI 编码代理：CLI（npm 包）覆盖 Termux/Linux/macOS/Windows，另有 Tauri v2 桌面应用与独立 Android APK。核心机制包括 PLAN/AGENT 双模式切换、最多 5 成员的多模型 Council 评议、git 检查点与逐轮回滚、MCP Hub（27 个内置预设）、跨端技能同步与 E2E 加密同步。内置 319 个 provider 预设，Anthropic API 未内置、需以自定义 provider 或经 OpenRouter 接入。需 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PLAN/AGENT 双模式与一键计划批准流程
- 多模型 Council 评议（最多 5 成员、1-3 轮、主席综合）
- git 检查点持久化与逐轮回滚、编辑快照 /undo
- MCP Hub 27 个内置预设，横跨 OAuth/GameDev/Dev/Local/Data 五类

## 适用场景

- 在 Termux 手机终端上运行编码代理并远程控制 PC
- 多模型共同评审代码方案后再执行编辑
- 桌面端用 Agent Browser 与 Repo Explorer 审查改动

## 场景标签

`编码 Agent` `代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: Coding agent and AI workspace across Terminal, Desktop, and Android.
> L16: <code>npm install -g termux-dev</code>
> L83:  **OpenRouter**, **Google** (Gemini), **DeepSeek**, **Groq**, **Mistral**, **OpenAI**, **Alibaba**, **MiniMax**, **

## 星数曲线

```mermaid
xychart-beta
    title "apvcode/Termux-Dev 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2027-01-01 52 → 2027-01-02 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d8b48fd595e6` · [字段定义](../../DATASET.md)*
