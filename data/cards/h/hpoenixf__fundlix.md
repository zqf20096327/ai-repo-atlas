# hpoenixf/fundlix

⭐ 58 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hpoenixf/fundlix) · [官网](https://hpoenixf.com/fundlix/) · 个人维护 · 中文 README

**自托管投资研究工作台：报告结论可回查原始证据**

自托管的财富管理与投资研究工作台，由 Agent/CLI、Data、Eval 与 Agent Engineering Suite 等模块组成：用户提出研究问题，Agent 生成带引用的报告，引用可回溯到原始 PDF 页面，且可重新打开同一报告而无需重跑研究。提供 npx 离线演示与源码运行路径，也支持 Docker Compose 启动工作区（需 PostgreSQL）。定位为研究工具：不执行交易，结果需对照原始来源核验。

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

- 报告引用可回溯到原始 PDF 页面，保存的报告可重新打开
- 含 Agent/CLI、Data、Eval、Agent Engineering Suite 多模块生态
- 提供无密钥的离线合成报告演示（npx 一条命令）
- Docker Compose 自托管工作区，内置独立 PostgreSQL

## 适用场景

- 对合成或自有财经报告做引用核验与重开查看
- 用 CLI 就 ETF 等投资研究问题生成可溯源报告
- 对保存的回答用模型或人工复核进行评分
- 检查开发任务是否关联其验收证据

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **Fundlix is a self-hosted workspace for wealth management and investment research.** Follow a citation back to its 
> L19: |**Fundlix Agent / CLI**|Ask a research question, check the cited sources, and reopen the same report.|CLI guide|
> L49: Without Docker, prepare PostgreSQL, then run `npm run workspace`. To research your own material, configure an autho

## 星数曲线

```mermaid
xychart-beta
    title "hpoenixf/fundlix 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 53 --> 59
    line [54, 57, 58]
```

2026-12-18 54 → 2026-12-22 58（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `89b8cdfae291` · [字段定义](../../DATASET.md)*
