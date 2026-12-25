# hpoenixf/fundlix

⭐ 59 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/hpoenixf/fundlix) · [官网](https://hpoenixf.com/fundlix/) · 个人维护 · 中文 README

**面向个人投资者与家庭理财的开源研究工作台，报告结论可回查原始证据**

自托管的个人财务与投资研究工作台：用户提出研究问题，由 agent 生成带引用的报告，并将结论回链到原始 PDF 等证据；配套 Data 模块读取带日期、来源与单位的金融数据，Eval 模块对已保存的回答做模型或人工复核。离线 CLI 示例使用内置合成数据，无需 API key 或数据库；自托管工作区通过 Docker Compose 或 PostgreSQL + npm 部署。README 明确不执行交易，且可信插件在无沙箱情况下运行本地 JavaScript。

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

- 生成的报告结论可回链到原始 PDF 页面等证据源
- 离线 CLI 示例无需账号、模型 key 或数据库
- 含 Agent/CLI、Data、Eval、Agent Engineering Suite 四个模块
- durable execution 支持重开同一 Run 的历史报告

## 适用场景

- 核对基金净值披露日期与实际可见日期的差异
- 对两份金融文件做对比并生成可复算的图表报告
- 对保存的研究回答做二次评估与证据核查

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: **A self-hosted personal finance workspace for comparing household decisions and tracing investment research back to
> L60: |**Fundlix Agent / CLI**|Ask a research question, check the cited sources, and reopen the same report.|CLI guide|
> L62: |**Fundlix Eval**|Grade saved answers without asking the same question again. Use model or human review when a rule

## 星数曲线

```mermaid
xychart-beta
    title "hpoenixf/fundlix 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25"]
    y-axis "stars" 53 --> 60
    line [54, 57, 58, 59]
```

2026-12-18 54 → 2026-12-25 59（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b1b58bf6cbf2` · [字段定义](../../DATASET.md)*
