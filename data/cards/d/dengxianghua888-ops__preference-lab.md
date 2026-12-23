# dengxianghua888-ops/preference-lab

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/dengxianghua888-ops/preference-lab) · 个人维护 · 中文 README

**把内容审核规则转成可溯源偏好数据的工具，供 ML/数据团队用**

面向构建内容审核数据集的 ML 与数据团队：用户以声明式 PolicyPack 定义审核规则（标签、证据要求、决策表），工具生成边界案例，经证据与规则门控比较候选结果，导出带原文、证据位置、规则快照与请求谱系的 DPO 偏好对（TRL/ShareGPT 格式）。支持 SQLite 断点续跑、预算上限与价格快照控制、Streamlit 运行看板。演示模式无外部模型调用；live 模式需自配模型凭证。0.3.0a1 版本已撤回；PyPI 未发布，需源码或 wheel 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 声明式 PolicyPack：固定词汇表、不可执行代码
- 导出带证据溯源（Unicode 证据位置、policy hash、请求谱系）的偏好对
- SQLite 检查点支持断点续跑，未知请求需显式决策
- 预算上限与模型价格快照，逐次调用可审计

## 适用场景

- 为新审核策略生成边界案例并检视分歧与弃权
- 追踪误判回溯到原文与证据区间
- 准备待人工复审的 DPO 候选训练数据

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: **Turn moderation policies into traceable preference data.**
> L5: For ML and data teams building content moderation datasets: define your rules, generate boundary cases, and export c
> L19: |Prepare candidate DPO data|Export chosen/rejected responses in TRL or ShareGPT format, with provenance for later r

## 星数曲线

```mermaid
xychart-beta
    title "dengxianghua888-ops/preference-lab 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 31 --> 52
    line [50, 51, 34, 33, 32, 32]
```

2026-11-24 50 → 2026-12-23 32（-18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `e308a3babc7f` · [字段定义](../../DATASET.md)*
