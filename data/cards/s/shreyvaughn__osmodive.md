# shreyvaughn/osmodive

⭐ 46 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/shreyvaughn/osmodive) · [官网](https://dive.osmosync.com) · 个人维护

**macOS 语音控制电脑操作 Agent，可用已有 Claude/ChatGPT 套餐运行**

面向 macOS 的语音控制 computer-use Agent：按住右 Option 说话或免手动模式，由 AI 代为点击、输入、滚动。机制上优先通过 macOS Accessibility 读取控件名称，仅在必要时请求一张截图；简单命令不经 AI 调用直接执行。支持 Claude 套餐（经 Claude Code）、ChatGPT 套餐（经 Codex CLI）、本地模型（Ollama/LM Studio）或任意 OpenAI chat 格式 API。默认开启风险步骤确认，密码框与未口述网址被代码规则拒绝。限制：无法实时跟随视频/游戏，本地模型路径尚未经真实测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音驱动点击/输入/滚动，支持并行多个请求与中途打断修正
- 控件名称优先、按需单张截图的屏幕读取方式
- 四种 AI 接入：Claude 套餐、ChatGPT/Codex、本地模型（Ollama/LM Studio）、API key
- 代码级安全规则：风险步骤确认、密码框与未口述网址拒绝

## 适用场景

- 用语音让 Mac 代为打开应用、操作界面、填写内容
- 依赖辅助功能的免手/低视力用户操作电脑
- 在已有 Claude 或 ChatGPT 套餐下无需额外 API 费用驱动电脑操作

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Talk to your Mac and AI clicks, types and scrolls for you.** OsmoDive is a voice-controlled computer-use agent for
> L114: 4. Anything else goes to the AI as a numbered list of control names. It answers with one step per line, and each s

## 星数曲线

```mermaid
xychart-beta
    title "shreyvaughn/osmodive 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 18 --> 48
    line [20, 46]
```

2026-12-20 20 → 2026-12-21 46（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `803f6b580593` · [字段定义](../../DATASET.md)*
