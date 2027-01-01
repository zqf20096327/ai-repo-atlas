# HosniBelfeki/actilo

⭐ 19 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/HosniBelfeki/actilo) · [官网](https://actilo.github.io) · 个人维护

**桌面语音/屏幕 agent：用自然语言让 PC 替你操作**

以单个 Go 二进制分发的桌面计算机使用（computer-use）agent：截取屏幕、读取辅助功能树后，由模型流式生成逐行命令并执行点击、输入、滚动等操作。支持 Drive/Background/Guide/Dry run 四种模式，安全检查（风险步骤审批、出口白名单、密钥脱敏、HUD 防护）写在代码层而非提示词。支持任意模型供应商、设备端英文语音合成、外部语音识别服务器，内置 MCP server 与 TypeScript/Python SDK。提供 Windows/macOS/Linux 安装包与 Docker 沙箱。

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

- 单 Go 二进制（4–10 MB），无 Python/Node/Electron 运行时
- 四种模式含 Dry run：仅规划并标记动作、不实际执行
- 代码级安全门：审批、出口 allowlist、秘钥脱敏、双击 Esc 接管
- MCP server 及 TypeScript/Python SDK 可供其他 agent 集成

## 适用场景

- 用语音让电脑自动整理报销单、填表、发邮件
- 让 agent 代为执行浏览器与桌面重复操作，随时接管
- 在 Dry run 下先预览动作再决定是否放行

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The open-source voice and screen agent for your desktop, and an alternative to OpenAI Skydive that also runs on Win
> L66: Actilo sees your screen, understands what you ask, and acts: it clicks, types and scrolls while you watch. The mode
> L71: - **Any model.** OpenAI, Anthropic, Google Gemini and Gemini Live, OpenRouter, Vercel AI Gateway, Ollama on your ow

## 星数曲线

```mermaid
xychart-beta
    title "HosniBelfeki/actilo 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 20
    line [5, 9, 10, 12, 14, 16, 19, 19]
```

2026-12-21 5 → 2027-01-01 19（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `b2adedf7b6a0` · [字段定义](../../DATASET.md)*
