# rodispantelis/AFAIA

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/rodispantelis/AFAIA) · [官网](https://pantelisrodis.blogspot.com/) · 个人维护

**多智能体框架：LLM 引导的数据分析与风险估计自动化**

实现论文 [1] 提出的引导式 LLM 风险分析框架，用生成式 AI 自动化数据分析工作流。机制为四阶段流水线：编排代理提供数据集元数据并由模型推荐聚类技术、模型生成实现代码、本地执行器运行代码并存储结果、模型汇总生成综合报告。全程要求人类监督者审批、反馈、手动编辑或退出保存（Human-in-the-Loo）。数据隐私设计：原始数据不发送给模型，仅上传元数据、模式概要与聚合统计，聚类与风险融合均在本地执行。需通过 .env 设置所用模型的 API key，经 settings.txt 配置 Provider、Model、workspace 等参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段流水线：推荐技术→生成代码→本地执行→生成综合报告
- 每个阶段提供审批/反馈/手动编辑/退出保存四种监督选项
- 本地执行设计：原始数据集不上传给 AI 模型
- 编排代理协调认知代理与确定性执行运行器

## 适用场景

- 对数据集自动化执行聚类分析与风险估计
- 需要在数据分析流程中人工审批每阶段输出的场景
- 原始数据不能外发、只在本地处理的数据分析任务
- 连接数据库服务器并由代理生成连接与分析脚本

## 场景标签

`多智能体` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L4: *A*F*A*I*A* * implements the guided LLM-based risk analysis framework introduced in [[1]](https://doi.org/10.48550/a
> L23: The framework consists of a deterministic workflow Orchestrator Agent that coordinates:
> L47: Currently the framework supports models of Google, OpenAI and Anthropic and is extensively tested with Gemini 4 neo

## 星数曲线

```mermaid
xychart-beta
    title "rodispantelis/AFAIA 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `37e9c74a5af4` · [字段定义](../../DATASET.md)*
