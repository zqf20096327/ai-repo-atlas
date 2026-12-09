# genlab-1c/prism

⭐ 63 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/genlab-1c/prism) · [官网](http://prism.genlab-1c.ru/) · 组织维护

**1С/BSL 代码生成的开源可执行基准与模型排行榜**

PRISM 是一个可执行的 LLM 基准，衡量模型为 1С:Предприятие 8（BSL 语言）编写代码的质量。按 SMOP 四轴（语法/语义/优化/平台）评分，代码通过 BSL Language Server、隐藏测试及对合成数据库的实际执行来验证。任务分两类：A 类纯算法（OneScript 执行）、B 类平台任务（Docker 中 headless-1С 执行）。提供 CLI 工具（mock 试跑、预算限制、断点续跑、结果提交校验），排行榜含 65 个模型、35 个任务、174 个测试用例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SMOP 四轴评分：S/M/O/P 向量而非单一分数，代码经编译器、隐藏测试与真实执行验证
- 适配 OpenRouter、GigaChat、YandexGPT、1С:Напарник 及 OpenAI 兼容 API（含本地 Ollama/vLLM）
- A 类任务在 OneScript 中执行，B 类平台任务在 Docker 中 headless-1С 对合成数据库执行
- 含成本预估/预算限制（--dry-run/--max-cost）、断点续跑、按技能标签的模型能力切片

## 适用场景

- 对比哪家模型的 1С 代码生成质量更好、具体弱在哪些技能
- 在 1С 环境下评估 vibe coding 的可行性与失效点
- 在本地用 Ollama/vLLM 跑通整个生成-评估流程（--mock 无需密钥）

## 场景标签

`代码生成` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L27: **PRISM** — открытый бенчмарк, который измеряет, **насколько хорошо ИИ пишет код для
> L47: - **Адаптеры к API моделей** — OpenRouter (Claude, GPT, Gemini, DeepSeek, Qwen, GLM…),
> L103:  - **L1 (машина)** — автооракулы: код компилируется (BSL Language Server / компилятор 1С),

## 星数曲线

```mermaid
xychart-beta
    title "genlab-1c/prism 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-18", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-09"]
    y-axis "stars" 56 --> 64
    line [57, 58, 59, 60, 61, 62, 63]
```

2026-11-10 57 → 2026-12-09 63（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6aae359a768d` · [字段定义](../../DATASET.md)*
