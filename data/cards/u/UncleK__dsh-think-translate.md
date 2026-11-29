# UncleK/dsh-think-translate

⭐ 90 · JavaScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/UncleK/dsh-think-translate) · 个人维护 · 中文 README

**DeepSeek Harness Web UI 的推理链/任务卡/答案多语言翻译插件**

以 DSH 插件形式安装的显示层翻译工具：将 DeepSeek Harness Web UI 中的思考链、任务卡、答案及自动审核拒绝理由译为 9 种目标语言，原文保留、译文不进入模型上下文。提供多 provider 按序自动回退、术语表（内置 60 条预设+自定义）、Markdown/代码/路径保护、浏览器端译文缓存。支持本地 Ollama 模型按需加载与空闲释放；凭据经 DSH 托管。与官方翻译插件互斥，需完整重启 DSH 生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 翻译思考链、任务卡、答案与审核拒绝理由，原文保留且译文不进入模型上下文
- 多 provider 按序回退：Ollama/Google/Bing/OpenAI/Anthropic，失败冷却 30 秒后重试
- 本地 Ollama 模型按需加载与空闲释放（默认 5 分钟，可选 1-60 分钟或关闭）
- 内置 60 条 AI/编程术语预设词表，每语言最多 128 条自定义术语

## 适用场景

- 非英语用户阅读 DeepSeek Harness 的推理过程与任务清单
- 本地 Ollama 模型驱动翻译、不经外部 API
- 团队统一 AI 术语译法（如"智能体"译为 AI agent）

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  Display-layer translation for DeepSeek Harness.
> L77: **Ollama · Google · Bing · OpenAI · Anthropic Messages API**
> L110: ### Local translation models: load and release on demand

## 星数曲线

```mermaid
xychart-beta
    title "UncleK/dsh-think-translate 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 48 --> 93
    line [56, 59, 64, 67, 70, 71, 51, 75, 80, 82, 84, 85, 86, 87, 88, 89, 90]
```

2026-10-27 56 → 2026-11-29 90（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a1f6d4ece3e9` · [字段定义](../../DATASET.md)*
