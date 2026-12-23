# Nanbeige/venus

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Nanbeige/venus) · 组织维护 · 中文 README

**基于 slime 的后训练与 agentic RL 扩展框架**

在 THUDM/slime 之上构建的后训练与 agentic RL 框架，提供多模态 agent 轨迹采集与 harness 支持（不绑定单一 agent 框架）、面向部署的 QAT/QAD 量化训练、模块化 On-Policy Distillation（6 种目标、多种监督信号）、声明式 YAML 工作流配置，以及通过 venus-insight 实现的端到端 RL 训练可观测性（本地 Parquet+DuckDB+FastAPI 工作台）。支持从源码安装工具链或构建 Docker GPU 训练容器。面向从事大模型后训练与强化学习训练的开发者/研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一协议代理采集 agent 轨迹，兼容多外部 harness 与多模态多轮任务
- 在线 NVFP4/FP8 QAT 与 Dense INT4 fake-QAT 及离线 QAD 训练
- 模块化 OPD：6 种蒸馏目标 × 多种监督信号可组合
- venus-insight 提供本地 Zstd Parquet + DuckDB 训练可观测工作台

## 适用场景

- 为 coding/GUI/多模态 agent 做在线 RL 或离线轨迹采集
- 对模型做面向部署的量化感知训练（QAT/QAD）
- 组合多种蒸馏目标与信号源做在线策略蒸馏
- 用 YAML 声明式配置管理大规模后训练实验与批量消融

## 场景标签

`强化学习` `模型量化` `LLM 可观测性` `微调` · 领域:评测与运维

## 证据(README 行号)

> L5: **Venus** is a post-training and agentic RL framework built on THUDM/slime, providing multimodal agent capture and C
> L13: - **Declarative YAML Configuration (`venus.config`)**: Splits each post-training run into independent task, harness

## 星数曲线

```mermaid
xychart-beta
    title "Nanbeige/venus 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 9
    line [3, 5, 6, 7, 8, 8]
```

2026-12-13 3 → 2026-12-23 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1d78169a3bb3` · [字段定义](../../DATASET.md)*
