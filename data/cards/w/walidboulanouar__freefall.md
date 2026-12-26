# walidboulanouar/freefall

⭐ 43,557 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/walidboulanouar/freefall) · [官网](freefall.run) · 个人维护

**macOS 语音+屏幕 agent：说话即让 AI 操作桌面**

面向 Mac/Windows/Linux（后两者为 preview）的语音与屏幕 agent：把屏幕流与语音喂给规划模型逐条生成命令，快速决策模型处理简单判断，每条命令经安全闸门后在本地执行。以 vendor:model 字符串接入 OpenAI、Anthropic、Gemini、OpenRouter、Ollama、LM Studio、vLLM 等任意 OpenAI 兼容服务，适配层为薄 HTTP 客户端。提供菜单栏应用与 Python CLI；支持本地 Whisper 转写与 Dry-run/Guide 等输入模式。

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

- 语音+屏幕双输入，边说话边执行，Esc 两下停止、触碰键鼠即暂停
- 一个 vendor:model 字符串切换规划模型，无厂商 SDK、均为 HTTP 适配
- 本地能力：本地 Whisper 语音转写、Ollama/LM Studio 本地模型、离线 Demo 模式
- 发布产物附 SHA256SUMS、SBOM 与签名构建证明，安装前校验

## 适用场景

- 用语音让 agent 在桌面应用里完成点击、查找等操作
- 全程使用本地模型与本地转写、数据不出本机的场景
- 以 Dry-run/Guide 模式让 AI 只演示或讲解而不实际操作

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L15: Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any 
> L151: - **Any model.** One `vendor:model` string picks the planner: OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM St

## 星数曲线

```mermaid
xychart-beta
    title "walidboulanouar/freefall 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 47755
    line [1577, 10540, 24865, 29952, 33274, 35725, 38434, 40056, 41480, 42601, 43557]
```

2026-12-16 1,577 → 2026-12-26 43,557（+41,980）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `64554c6f6b3e` · [字段定义](../../DATASET.md)*
