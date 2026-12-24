# UncleK/dsh-think-translate

⭐ 100 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/UncleK/dsh-think-translate) · 个人维护 · 中文 README

**DeepSeek Harness Web UI 的推理链/任务/答案显示层翻译插件**

以 DSH 插件形式安装，将 DeepSeek Harness Web UI 中的推理过程、任务卡片与答案翻译为 9 种目标语言，保留原文且译文不进入模型上下文。支持多 provider 顺序回退（Ollama 本地模型按需加载/闲置释放）、OpenAI 兼容与 Anthropic Messages 自定义端点、DSH 凭据托管、60 条技术术语表与每语言 128 条自定义词条、浏览器内翻译缓存与失败冷却重试。与官方翻译插件互斥运行。安装后需完全重启 DSH。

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

- 翻译推理链、任务卡与答案，原文保留且译文不进入模型上下文
- 多 provider 按序回退，Ollama 本地模型按需加载与闲置释放
- 内置 60 条 AI/编程术语表，支持每语言 128 条自定义词条
- 复用 DSH 已配置 provider 自动发现，密钥经 DSH 凭据托管

## 适用场景

- 以非英语阅读 DeepSeek Harness 的推理过程与回答
- 用本地 Ollama 模型离线完成界面翻译
- 通过术语表保持产品名与技术术语翻译一致

## 场景标签

 · 领域:开发者工具/本地化

## 证据(README 行号)

> L3:  Display-layer translation for DeepSeek Harness.
> L32: dsh plugin --profile web add dsh-think-translate

## 星数曲线

```mermaid
xychart-beta
    title "UncleK/dsh-think-translate 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 86 --> 101
    line [87, 88, 89, 90, 91, 93, 94, 97, 98, 99, 100]
```

2026-11-25 87 → 2026-12-24 100（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f14003584208` · [字段定义](../../DATASET.md)*
