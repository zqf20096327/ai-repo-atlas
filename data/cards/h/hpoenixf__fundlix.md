# hpoenixf/fundlix

⭐ 57 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/hpoenixf/fundlix) · [官网](https://hpoenixf.com/eff-agent-article/open-etf-agent) · 个人维护 · 中文 README

**自托管投资研究工作台：报告结论可回查原始证据**

自托管的财富管理与投资研究工作台，核心机制是引用回溯：从报告中的引用跳转到原始 PDF 页面，并可重新打开历史报告而无需重新运行研究。提供离线 CLI（含合成报告示例，无需模型密钥）与 Docker Compose 或自备 PostgreSQL 的工作区两种运行方式；研究自有材料需自行配置授权的模型与工具。明确不执行交易，信任插件在无沙箱下运行本地 JavaScript。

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

- 引用可回溯至原始 PDF 页面，报告可复开而无需重跑
- 离线 CLI 示例无需模型密钥，使用合成报告
- 支持 Docker Compose 或 PostgreSQL 自部署
- 定时研究与持久化执行（checkpointing/durable execution）

## 适用场景

- 核验投资报告中某项披露是否出自原始文件
- 定时运行研究任务并保留可复开的答案
- 对已保存的 CLI 答案做离线评分与诊断

## 场景标签

`金融量化` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: **Fundlix is a self-hosted workspace for wealth management and investment research.** Follow a citation back to its 
> L9: Try the no-key workspace or run the offline CLI.
> L36: Without Docker, prepare PostgreSQL, then run `npm run workspace`. To research your own material, configure an autho

## 星数曲线

```mermaid
xychart-beta
    title "hpoenixf/fundlix 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 53 --> 58
    line [54, 57]
```

2026-12-18 54 → 2026-12-19 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1e8d7258f2d6` · [字段定义](../../DATASET.md)*
