# UncleK/dsh-think-translate

⭐ 93 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/UncleK/dsh-think-translate) · 个人维护 · 中文 README

**将 DeepSeek Harness 思维链与答案翻译为 8 种语言的插件**

DeepSeek Harness（DSH）Web UI 的显示层翻译插件：把推理思维链、任务卡片、自动审查拒绝理由和答案实时翻译为 9 种目标语言，原文保留且译文不进入模型上下文。译文通过用户配置的多 provider 链完成（Ollama、Google、Bing、OpenAI、Anthropic），支持顺序回退、冷却重试、术语表强制一致、本地模型按需加载与空闲释放，凭据由 DSH 托管。通过 dsh plugin 命令安装，需完整重启 DSH Web 生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 推理/任务卡/答案的显示层翻译，原文保留且译文不进入模型上下文
- 多 provider 回退链：Ollama·Google·Bing·OpenAI·Anthropic Messages API
- 内置 60 条技术术语表 + 每语言 128 条自定义术语，代码/路径/命令保持不变
- 本地 Ollama 模型按需加载与空闲自动释放

## 适用场景

- 非英语用户阅读 DeepSeek Harness 的推理过程与任务卡
- 用本地 Ollama 模型离线翻译思维链
- 通过术语表让 AI 术语翻译保持一致

## 场景标签

 · 领域:开发者工具/本地化翻译

## 证据(README 行号)

> L3:  Display-layer translation for DeepSeek Harness.
> L27: Enable either this plugin or the official reasoning translator. Both take over the reasoning interface. While the o
> L77: **Ollama · Google · Bing · OpenAI · Anthropic Messages API**

## 星数曲线

```mermaid
xychart-beta
    title "UncleK/dsh-think-translate 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-10", "2026-12-11"]
    y-axis "stars" 79 --> 94
    line [80, 82, 84, 85, 86, 87, 88, 89, 90, 91, 93, 93]
```

2026-11-12 80 → 2026-12-11 93（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `74977dbeca72` · [字段定义](../../DATASET.md)*
