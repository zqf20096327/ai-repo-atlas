# AISoltani/humanizer-omni

⭐ 5 · HTML · MIT · 推送 2026-12-13 · [GitHub](https://github.com/AISoltani/humanizer-omni) · 个人维护

**为写作者把 AI 文本改写为人类风格且保留事实的工具**

以单个 ZIP 技能包形式分发的文本改写工具：先检测文本体裁（学术/法律/技术/社媒等 12 类）与 13 种语言，再按 40 条编号的 AI 写作模式清单重写；每次改写后用 fact-lock 校验数字、日期、链接、引用等事实，丢失或编造则回退。评分与检测离线在本机运行，改写调用用户已有模型（多 provider 或本地运行时）。提供 Claude/ChatGPT/Gemini 技能上传、多个编码 agent 的一键安装脚本、CLI、MCP 服务器与网页编辑器。README 声明不承诺绕过 AI 检测器。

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

- 自动检测 12 种体裁与 13 种语言并按体裁保留必要表达
- fact-lock 在每次改写后校验数字/链接/引用，发现丢失或编造即回退
- 离线 0-100 评分，40 条模式各有编号、修法与"何时不动"规则
- 单 ZIP 同时支持 Claude/ChatGPT/Gemini 技能、CLI、MCP 服务器与安装脚本

## 适用场景

- 把 AI 起草的论文摘要或报告改得更像人写的
- 社媒文案按平台语气改写并保留 emoji/标签
- CI 或编辑器里作为 MCP 工具对文档做 AI 痕迹审计
- 本地模型离线改写私有文本

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9:  Make AI drafts read like you wrote them. Every fact stays where it was.
> L19: Humanizer Omni finds the habits that give machine writing away and rewrites them out without touching a name, a num
> L45:  Any model Claude, GPT, Gemini, OpenRouter, Azure, Groq, DeepSeek, Mistral, local Ollama and LM Studio, or the Clau

## 星数曲线

```mermaid
xychart-beta
    title "AISoltani/humanizer-omni 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-14 3 → 2026-12-18 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7f0fe09cc0e0` · [字段定义](../../DATASET.md)*
