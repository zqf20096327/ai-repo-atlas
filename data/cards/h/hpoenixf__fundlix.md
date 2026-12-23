# hpoenixf/fundlix

⭐ 58 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hpoenixf/fundlix) · [官网](https://hpoenixf.com/fundlix/) · 个人维护 · 中文 README

**自托管投资研究工作台：报告结论可回查原始证据**

Fundlix 是一个自托管的财富管理与投资研究工作台，核心机制是引用溯源：打开合成的金融报告，查看引用的 PDF 原文页面，并可在不重跑研究的情况下重新打开同一份报告（Run ID 复用）。生态包含 Agent/CLI、财务数据读取模块（带日期、来源、单位）、答案评分 Eval 模块和开发任务证据核查套件。支持离线 CLI（demo 无需模型 key）与 Docker/PostgreSQL 自托管工作区；不含交易执行功能，PDF 读取器非 OCR。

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

- 引用溯源：报告结论可回查原始 PDF 页面并按 Run ID 重开
- 四模块生态：Agent/CLI、Data、Eval、Agent Engineering Suite
- 离线 demo 无需模型 key，真实提问走用户授权的 provider
- 持久化执行：任务保存与重开，兼容不活跃 run 的升级处理

## 适用场景

- 核验一份 ETF（如 IVV）披露报告的引用是否属实
- 对已保存的研究回答做事后评分，无需重新提问
- 自托管一个可溯源的投资研究工作区

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **Fundlix is a self-hosted workspace for wealth management and investment research.** Follow a citation back to its 
> L19: |**Fundlix Agent / CLI**|Ask a research question, check the cited sources, and reopen the same report.|CLI guide|
> L47: From the checkout, run `docker compose up --build --wait` and open the local workspace. Requires Docker Engine 28+ 

## 星数曲线

```mermaid
xychart-beta
    title "hpoenixf/fundlix 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 53 --> 59
    line [54, 57, 58, 58]
```

2026-12-18 54 → 2026-12-23 58（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8e255d5e6aa9` · [字段定义](../../DATASET.md)*
