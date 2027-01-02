# aijacob/ada

⭐ 6 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aijacob/ada) · 个人维护

**面向个人用户的桌面 AI 伴侣：光形态化身+语音助手+电脑操作代理**

ADA 是一个 Electron 桌面应用，以 Three.js 渲染的光形态化身呈现，内置多角色调度、长期记忆、知识库、定时任务与自动化作业。语音链路自带 Whisper 语音识别与 Kokoro 语音合成，离线可用；推理后端支持内置离线模型、Ollama、LM Studio、Groq、OpenRouter 等，并按硬件自动选型安装本地模型。可通过自然语言操作屏幕（点击、输入、截图、文件、邮件），含审批卡、倒计时、dry run、guide mode 等安全机制，并可通过 `ada mcp` 暴露为 MCP 服务器供 Claude Code/Cursor 等调用。提供 Windows/macOS 安装包，未签名首次运行需手动放行。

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

- Three.js 光形态化身，支持 Studio 面板自定义发型、肩形、光效与粒子
- 内置 Whisper 识别与 Kokoro 语音，首启即离线可用；自动安装 Ollama 并按显卡/内存选型模型（Qwen3 30B-A3B/4B/1.5B）
- 屏幕操作代理：background/drive 模式、dry run、guide mode、审批卡与倒计时
- `ada mcp` 使其成为 MCP 服务器，供 Claude Code、Cursor、Codex、OpenCode 等客户端调用

## 适用场景

- 语音召唤桌面助手，代为操作 Word、浏览器等应用
- 在本地离线运行一个有记忆的多角色 AI 伴侣
- 把 ADA 的屏幕观察能力通过 MCP 接入自己的 agent 工作流
- 为行动不便用户以语音与 guide mode 引导使用应用

## 场景标签

`AI 助手` `语音 Agent` `Agent 记忆` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L17: Behind the light is a real assistant. ADA hears you, decides which character should answer, recalls what she knows 
> L32: - install Ollama and run `ollama pull qwen2.5:7b` (free, private, on your PC)
> L61: **Works out of the box.** The installer carries ADA's speech recogniser (Whisper base, multilingual) and her natura

## 星数曲线

```mermaid
xychart-beta
    title "aijacob/ada 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-20 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9de4365d7016` · [字段定义](../../DATASET.md)*
