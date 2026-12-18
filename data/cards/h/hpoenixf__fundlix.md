# hpoenixf/fundlix

⭐ 57 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/hpoenixf/fundlix) · [官网](https://hpoenixf.com/eff-agent-article/open-etf-agent) · 个人维护 · 中文 README

**自托管投资研究工作台：报告结论可回查原始证据**

自托管的财富管理与投资研究工作台，核心机制是引用溯源：用户可从报告中的引用跳转到原始 PDF 页面，并可重新打开原报告而无需重新运行研究。提供两种形态：带 Docker/PostgreSQL 部署的研究工作区，以及离线 CLI（Node.js 22+）。基于 durable execution 的 agent 运行时，支持运行恢复、工具控制、定时研究与用量统计。不含交易执行；可信插件以无沙箱方式运行本地 JavaScript。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引用可回溯到原始 PDF 页面，报告可重新打开
- 基于 checkpointing/durable execution 的 agent 运行时，支持恢复不合格的原始运行
- 离线 CLI 示例无需模型 key 即可运行
- 提供验证记录说明每个构建的测试范围

## 适用场景

- 跟踪投资报告中某条结论的原始出处
- 用自有材料配置模型后做定时研究报告
- 本地复现演示：打开合成报告并检查引用页

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **Fundlix is a self-hosted workspace for wealth management and investment research.** Follow a citation back to its 
> L27: npm run agent -- --case document-compare
> L74: Live research requires your own authorized provider. The validation runner is for fixed-input verification, not ord


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `0892bca65901` · [字段定义](../../DATASET.md)*
