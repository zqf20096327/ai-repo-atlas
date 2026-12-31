# tasirm/zero

⭐ 10 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/tasirm/zero) · [官网](https://askzero.vercel.app) · 个人维护

**Windows 桌面语音+屏幕自主 AI 代理，免费替代 OpenAI Skydive**

本地优先的 Windows 11/10 桌面代理：用户以英语或 Hinglish 语音指挥，Zero 通过多信号元素定位（Grounding v2）、6 层屏幕感知与 change-gated 关键帧实时画面执行点击/输入/导航，支持打断、指点不点击的 Guide 模式与 dry-run 预览。安全机制包括统一策略引擎、按应用权限、审计时间线与撤销日志；Teach Mode 2.0 可录制并签名分享 .zero-skill 工作流。模型侧为 BYOK 多密钥池或 Ollama/LM Studio/vLLM 本地运行，无需订阅。当前发布为未签名 EXE（MIT 许可）。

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

- 英语/Hinglish 语音控制，支持中途打断与队列指令
- Grounding v2 元素定位：合成场景 99.0% accuracy@1，0% 误点击
- 统一策略引擎、按应用权限、审计时间线与撤销日志
- Teach Mode 2.0 录制语义/映射步骤，.zero-skill 签名分享

## 适用场景

- 语音指挥电脑完成打开应用、点击、填表等桌面操作
- 录制一次工作流后在多台机器重放
- 通过 MCP 把桌面工具接入 Claude Code/Cursor 等客户端
- 需要本地模型、不将屏幕数据上传云端的自动化场景

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Zero** is a fast, local-first autonomous **AI voice & screen desktop agent for Windows 11 & 10** — a **$0 free-ti
> L14: > *Standalone native Python engine with a warm compiled C# UIAutomationClient daemon — supports Gemini 3.1 Flash-Li
> L64: - **$0 free-tier multi-key pools** — Gemini, Groq, NVIDIA Nemotron with encrypted keys and automatic 429 failover; 

## 星数曲线

```mermaid
xychart-beta
    title "tasirm/zero 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 11
    line [6, 10, 10]
```

2026-12-28 6 → 2026-12-31 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1b18bfd9f5ec` · [字段定义](../../DATASET.md)*
