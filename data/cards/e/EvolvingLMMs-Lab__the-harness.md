# EvolvingLMMs-Lab/the-harness

⭐ 210 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/EvolvingLMMs-Lab/the-harness) · [官网](https://agent.lmms-lab.com) · 组织维护 · 中文 README

**自主运行的开源 Agent（Ghost Bot）及其本地运行时（The Harness）**

LMMs-Lab 开源的两层产品：The Harness 是一个本地最小运行时，提供四层架构（语言模型按需推理、本地程序与习得技能、零 token 的 Git 行为树反应层、安全层）；Ghost Bot 是运行其上的自主 Agent，带持久身份、记忆、日历、多渠道聊天与桌面/浏览器/工作区环境。模型侧支持托管 API、Ollama 本地模型与 ACP 编码 Agent；桌面端提供 macOS/Windows/Linux 安装包，CLI 需 Python 3.11+，通过 pip/npm/brew 安装。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Git 行为树先处理事件，零 token 成本，语言模型仅在需要判断时唤醒
- 安全边界机制：位置权限、显式授权、每日预算上限、不可信输入隔离
- 支持托管 API（OpenRouter/OpenAI/Anthropic/DeepSeek/Qwen）、Ollama 本地模型与 ACP 编码 Agent
- 包化环境（computer/browser/workspace）首次使用时自动安装

## 适用场景

- 让自主 Agent 持续处理通知、日历与消息等日常事件
- 用本地反应规则低成本自动执行重复性任务
- 把本地 GPU 上的模型接入统一 Agent 运行时

## 场景标签

`Agent 框架` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L25: Most agents wait for a prompt, run on a fixed cron script, or drown you in approval dialogs. **The Harness** is a m
> L30: - **Any model, any coding agent.** Use hosted model APIs (OpenRouter, OpenAI, Anthropic, DeepSeek, Qwen), local mod

## 星数曲线

```mermaid
xychart-beta
    title "EvolvingLMMs-Lab/the-harness 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 192 --> 210
    line [193, 209]
```

2026-12-10 193 → 2026-12-12 209（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `5d166deff741` · [字段定义](../../DATASET.md)*
