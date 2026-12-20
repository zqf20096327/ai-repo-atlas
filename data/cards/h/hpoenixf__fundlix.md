# hpoenixf/fundlix

⭐ 57 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/hpoenixf/fundlix) · [官网](https://hpoenixf.com/eff-agent-article/open-etf-agent) · 个人维护 · 中文 README

**自托管投资研究工作台：报告结论可回查原始证据**

自托管的财富管理与投资研究工作区，围绕可追溯性设计：生成的研究报告附带引用，可跳转查看原始 PDF 页面，并可重新打开同一份报告而无需重新运行研究。提供离线 CLI 与 Docker/PostgreSQL 部署的 Web 工作区两种形态，演示用例无需模型 key。限制包括不执行交易、可信插件在无沙箱环境运行本地 JavaScript、PDF 阅读器不做 OCR 也不隔离恶意文件，作者声明完成不等于金融准确性或生产可用。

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

- 报告引用可回查原始 PDF 页面并保留原始字节
- 支持研究与执行的复现/重放，无需重新运行
- 提供离线 CLI 演示与 Docker Compose 自托管工作区
- 可选 BYOK：配置自己的模型提供方与工具

## 适用场景

- 查阅 ETF 与财报研究并核验结论的原始出处
- 自托管个人投资研究工作区
- 离线运行示例了解 agent 检查点与可恢复执行机制

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **Fundlix is a self-hosted workspace for wealth management and investment research.** Follow a citation back to its 
> L40: Without Docker, prepare PostgreSQL, then run `npm run workspace`. To research your own material, configure an autho

## 星数曲线

```mermaid
xychart-beta
    title "hpoenixf/fundlix 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 53 --> 58
    line [54, 57, 57]
```

2026-12-18 54 → 2026-12-20 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d4903f3d9c85` · [字段定义](../../DATASET.md)*
