# UncleK/dsh-think-translate

⭐ 104 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/UncleK/dsh-think-translate) · 个人维护 · 中文 README

**DeepSeek Harness Web UI 的思考链/任务卡/答案翻译插件**

为 DeepSeek Harness（DSH）Web UI 提供显示层翻译的插件：将推理过程、任务卡片与答案翻译为 9 种目标语言之一，保留原文且翻译不进入模型上下文。支持多提供方按顺序自动回退、失败冷却后重试、内置与自定义术语表、代码/路径/命令保护，以及 Ollama 本地模型按需加载与空闲释放。通过 dsh plugin 命令安装，设置存于浏览器与 DSH profile，凭据由 DSH 管理。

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

- 推理、任务卡、答案及自动审查拒绝原因的翻译，原文保留
- 多提供方顺序回退与错误语言检测重试
- 内置 60 条 AI/编程术语表，支持每语言 128 条自定义词条
- Ollama 本地模型按需加载、空闲自动释放

## 适用场景

- 非英语用户阅读 DeepSeek Harness 中的推理与回答
- 团队统一术语的定制化翻译（术语表）
- 断网或隐私场景下用本地 Ollama 模型完成翻译

## 场景标签

 · 领域:开发者工具/AI 界面辅助

## 证据(README 行号)

> L3:  Display-layer translation for DeepSeek Harness.
> L77: **Ollama · Google · Bing · OpenAI · Anthropic Messages API**

## 星数曲线

```mermaid
xychart-beta
    title "UncleK/dsh-think-translate 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 89 --> 104
    line [90, 91, 93, 94, 97, 98, 99, 100, 101, 103, 103]
```

2026-12-03 90 → 2027-01-02 103（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `afeb9e161943` · [字段定义](../../DATASET.md)*
