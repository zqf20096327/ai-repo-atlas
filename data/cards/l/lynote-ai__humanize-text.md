# lynote-ai/humanize-text

⭐ 3,294 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lynote-ai/humanize-text) · [官网](https://lynote.ai/ai-humanizer) · 组织维护 · 中文 README

**开源 AI 文本人性化工具：多步重写让 AI 生成文本更自然**

以 Python 库形式提供的 AI 文本重写流水线：组合两次高温 LLM 重写与两次跨引擎机器翻译（Google Translate、Niutrans），经远距离语言链（中→日→芬兰→英）重构文本，每步中间结果可追溯为 JSON。支持 deepseek（默认）、OpenRouter 等 OpenAI 兼容端点，提供 standard/advanced/focus 三档强度。可用 Python CLI、n8n 工作流或 Docker 运行；附结构优先训练数据管线与自研托管 API 的对比说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 步链式管线：LLM 高温重写 + 双引擎机器翻译，步骤可追溯
- 三档强度：standard / advanced（多轮重写）/ focus（检测引导反馈）
- 支持 CLI、n8n 无代码工作流、Docker 三种运行方式
- 开源结构优先训练数据管线（SFT→KTO）供研究复用

## 适用场景

- 把 AI 起草的文稿重写为更自然的表达
- 自托管 REST 端点批量处理文本
- 研究 AI 文本风格特征与重写策略

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Open-source AI humanizer: rewrite AI-generated drafts into natural, human-sounding prose — and see every step it t
> L55: The open pipeline combines two LLM rewrites with two machine-translation hops across distant languages and differen
> L50: - **Three ways to run it.** Python CLI, a no-code n8n workflow, or Docker.

## 星数曲线

```mermaid
xychart-beta
    title "lynote-ai/humanize-text 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3276 --> 3500
    line [3449, 3453, 3455, 3451, 3455, 3461, 3466, 3467, 3473, 3471, 3473, 3474, 3478, 3482, 3431, 3432, 3433, 3423, 3426, 3429, 3418, 3419, 3420, 3422, 3431, 3294]
```

2026-11-26 3,449 → 2026-12-25 3,294（-155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `050e8215da8c` · [字段定义](../../DATASET.md)*
