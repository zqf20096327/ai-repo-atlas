# microsoft/evolving-intent

⭐ 32 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/microsoft/evolving-intent) · [官网](https://arxiv.org/abs/2607.20734) · 组织维护

**微软研究院的多轮演化意图 LLM 评测框架**

微软研究院 AIIL 团队的研究项目，研究 LLM 在多轮对话中随用户意图演化（增量揭示、修订、切换）时的表现。框架将 GSM8K、BIRD-SQL、BrowseComp+、SWE-Bench Verified 等静态单轮基准改造为动态多轮对话环境，包含意图抽取、反事实扩展、用户模拟与评测五个阶段，保持原任务评测协议不变。模型调用通过 OpenAI SDK 接入 Azure OpenAI 或 OpenAI，需配置 API key，以 conda 环境运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将现有静态基准转化为意图演化的多轮对话环境，保留原评测协议
- 五种对话场景：fully-specified、argument-reveal、argument-revision、function-switch、combined
- 提供 DataLoader 式用户模拟接口与确定性 eval 模式
- 支持 GSM8K、BIRD-SQL、BrowseComp+、SWE-Bench Verified 四类基准

## 适用场景

- 评测 LLM 在多轮意图修订与切换下的表现退化
- 为 LLM 对话能力研究构建动态多轮评测数据
- 对多个模型在演化意图设定下做对比实验

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A research project from Microsoft Research, AI Interaction and Learning (AIIL).
> L13: This work studies how well LLMs track and act on
> L186: @inproceedings{tack2027llms,

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/evolving-intent 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-27 31 → 2026-12-26 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4f7aeffa987f` · [字段定义](../../DATASET.md)*
