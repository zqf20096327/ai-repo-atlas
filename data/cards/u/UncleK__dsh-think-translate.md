# UncleK/dsh-think-translate

⭐ 100 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/UncleK/dsh-think-translate) · 个人维护 · 中文 README

**将 DeepSeek Harness Web UI 的思考链/任务卡/回答翻译为 8 种语言的插件**

DeepSeek Harness（DSH）Web UI 的显示层翻译插件：对推理思考链、任务卡片、回答及自动审核拒绝原因做翻译展示，原文保留且译文不进入模型上下文。支持 9 种目标语言，内置 60 条 AI/编程术语表并可自定义每语言 128 条术语；通过 Ollama 或云服务翻译，按启用的顺序自动回退，失败冷却 30 秒后重试；本地模型按需加载与空闲释放。安装需完整重启 DSH Web，与官方推理翻译插件互斥。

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

- 推理/任务卡/回答的显示层翻译，原文保留且不进入模型上下文
- 内置与自定义术语表，代码/路径/命令免翻译保护
- 多 provider 回退链与 30 秒冷却重试机制
- Ollama 本地模型按需加载、空闲自动释放（1-60 分钟或关闭）

## 适用场景

- 非英语用户阅读 DeepSeek 推理过程的思考链与回答
- 团队统一 AI 术语的翻译口径（术语表）
- 用本地 Ollama 模型离线完成界面翻译

## 场景标签

 · 领域:开发者工具/本地化插件

## 证据(README 行号)

> L3:  Display-layer translation for DeepSeek Harness.
> L4:  Read the reasoning, follow the tasks, and understand the answers. Originals are preserved; translations stay out of
> L77: **Ollama · Google · Bing · OpenAI · Anthropic Messages API**

## 星数曲线

```mermaid
xychart-beta
    title "UncleK/dsh-think-translate 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 86 --> 101
    line [87, 88, 89, 90, 91, 93, 94, 97, 98, 99, 100, 100]
```

2026-11-26 87 → 2026-12-25 100（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f4dc34581053` · [字段定义](../../DATASET.md)*
