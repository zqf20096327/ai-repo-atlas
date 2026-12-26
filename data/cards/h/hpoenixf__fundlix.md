# hpoenixf/fundlix

⭐ 59 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hpoenixf/fundlix) · [官网](https://hpoenixf.com/fundlix/) · 个人维护 · 中文 README

**自托管个人理财研究工作台：报告结论可回查原始证据**

Fundlix 是一个自托管的财富管理与投资研究工作台，核心机制是把生成的投资研究报告回链到原始证据（如 PDF 具体页），并支持重开历史 Run 复现同一报告。生态含 CLI/Agent、数据读取、评估（Eval）、任务验收检查（Suite）与部署工作流（DevOps）五个模块。离线示例无需模型 key 与数据库；真实研究需自行配置授权的模型与工具。明确不支持交易执行，可信插件运行本地 JavaScript 且无沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 报告结论可回链到原始 PDF 具体页并重开同一记录（RUN_ID）
- 生态含 Agent/CLI、数据读取、评估、验收检查与 DevOps 五个模块
- 支持持久化执行与 Run 的检查点续跑
- 提供离线合成示例，无需账号、模型 key 或数据库

## 适用场景

- 自托管管理个人投资研究并核验引用来源
- 对比家庭财务决策并计算现金缓冲
- 对已保存的研究答案做模型或人工评估
- 在本地以 Docker 运行研究工作台

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L62: |**Fundlix Agent / CLI**|Ask a research question, check the cited sources, and reopen the same report.|CLI guide|
> L72: From the checkout, run `docker compose up --build --wait` and open the local workspace. Requires Docker Engine 28+ 
> L112: Choose the offline demo or real Research CLI. Real questions use your authorized provider and never fall back to a

## 星数曲线

```mermaid
xychart-beta
    title "hpoenixf/fundlix 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 53 --> 60
    line [54, 57, 58, 59, 59]
```

2026-12-18 54 → 2026-12-26 59（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `28367626b80a` · [字段定义](../../DATASET.md)*
