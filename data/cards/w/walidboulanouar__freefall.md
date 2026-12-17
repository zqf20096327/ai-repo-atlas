# walidboulanouar/freefall

⭐ 10,540 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/walidboulanouar/freefall) · [官网](freefall.run) · 个人维护

**macOS 语音+屏幕操作 agent，用户说一句话即代为点击执行**

面向 macOS 的语音与屏幕 agent：持续流式截屏与语音转写输入规划模型，规划模型逐行输出命令并由执行器在本机点击/输入，快速判定问题交给决策模型处理；支持 Dry-run/Background/Drive/Guide 四种模式、双重 Esc 停止、发送/删除/支付前确认。模型通过 vendor:model 字符串选择，适配器均为 HTTP 客户端。提供菜单栏 App（DMG/一行脚本安装）与 CLI，本地决策与语音回复可无网络运行；Demo 模式无需 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 边说边执行：屏幕流+语音流输入规划模型，命令流式逐行执行
- 支持 OpenAI/Anthropic/Gemini/OpenRouter/Ollama/LM Studio/vLLM 等任意模型，无 vendor SDK
- 本地 Whisper 服务器语音转写，音频只发 127.0.0.1 回环地址
- MCP server 与 brain server：其他 agent（Claude Code、Cursor 等）可经同一安全门发送命令

## 适用场景

- 用语音让 agent 在 macOS 应用里完成搜索、输入、切换标签等操作
- dry-run 模式预演计划步骤后再实际执行
- 希望语音数据不离开本机的语音控制场景
- 让 Claude Code/Cursor 等工具通过 MCP 观察屏幕并发起操作

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L11: Freefall is a voice and screen agent for macOS that works with any model: OpenAI, Anthropic, Google Gemini, OpenRou
> L76: - **Any model.** One `vendor:model` string picks the planner: OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "walidboulanouar/freefall 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 681 --> 11436
    line [1577, 10540]
```

2026-12-16 1,577 → 2026-12-17 10,540（+8,963）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `03474671132f` · [字段定义](../../DATASET.md)*
