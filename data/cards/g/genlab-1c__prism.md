# genlab-1c/prism

⭐ 71 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/genlab-1c/prism) · [官网](http://prism.genlab-1c.ru/) · 组织维护

**评测 LLM 生成 1C:Enterprise (BSL) 代码的开源基准**

可执行基准测试，通过生成、编译、隐藏测试以及针对合成配置的执行来评估 BSL 代码生成。使用 SMOP 方法论从四个维度（语法、语义、优化、平台）进行评分，而非简单的 pass/fail。通过 OpenRouter、GigaChat、YandexGPT、1S:Naparnik 以及兼容 OpenAI 的 API 提供模型适配器。包含算法 (A) 和平台 (B) 任务；平台任务在 Docker 中的无头 1C 环境下运行。提供 CLI，具备模拟运行、成本跟踪、检查点/恢复以及结果提交命令。发布了一个排行榜，包含 65 个模型和 HuggingFace 上的数据集。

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

- SMOP 四维评分（S/M/O/P），基于实际代码执行
- OpenRouter、GigaChat、YandexGPT 和兼容 OpenAI 的本地运行时的适配器
- 带有模拟运行 (--mock) 和成本限制 (--max-cost) 的 CLI
- 发布排行榜，包含 65 个模型以及一个 HuggingFace 数据集

## 适用场景

- 寻找在 1C 中编写代码较优的 LLM
- 运行可重现的代码生成评估
- 按任务类别（日期、查询、元数据）检查模型优势/劣势

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Исполняемый бенчмарк генерации кода 1С:Предприятие (BSL) с помощью ИИ.
> L47: - **Адаптеры к API моделей** — OpenRouter (Claude, GPT, Gemini, DeepSeek, Qwen, GLM…),
> L103:  - **L1 (машина)** — автооракулы: код компилируется (BSL Language Server / компилятор 1С),

## 星数曲线

```mermaid
xychart-beta
    title "genlab-1c/prism 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 59 --> 72
    line [60, 61, 62, 63, 64, 65, 67, 68, 71, 71]
```

2026-11-27 60 → 2026-12-26 71（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `806ba54acefa` · [字段定义](../../DATASET.md)*
