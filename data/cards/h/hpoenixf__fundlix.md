# hpoenixf/fundlix

⭐ 60 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hpoenixf/fundlix) · [官网](https://hpoenixf.com/fundlix/) · 个人维护 · 中文 README

**自托管个人财务研究工作台，报告结论可回查证据**

自托管的财富管理与投资研究工作台，核心是让 agent 产出的研究报告链接回原始证据（PDF 页码、数据来源），支持家庭现金流、基金配置对比与定时研究任务。由 CLI、Data、Eval、Suite、DevOps 等模块组成生态：CLI 可离线生成合成示例报告，Data 读取带日期与来源的财务数据，Eval 对已存答案做模型或人工复评。无交易执行功能；可信插件在本地无沙箱运行 JavaScript，PDF 读取器非 OCR。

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

- 研究报告回链原始证据，可重开同一条 Run 记录
- 离线合成示例无需 API key、账号或数据库
- npx 分发的 CLI 与 Docker Compose 自托管工作区两条使用路径
- 模块化生态：Agent/CLI、Data、Eval、Suite、DevOps

## 适用场景

- 对比基金或家庭财务决策并核查报告引用的原始出处
- 让定时研究任务产出的报告不丢失、可回放
- 对已保存的研究答案用模型或人工评审打分

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **A self-hosted personal finance workspace for comparing household decisions and tracing investment research back to
> L64: |**Fundlix Eval**|Grade saved answers without asking the same question again. Use model or human review when a rule
> L112: Choose the offline demo or real Research CLI. Real questions use your authorized provider and never fall back to a

## 星数曲线

```mermaid
xychart-beta
    title "hpoenixf/fundlix 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 53 --> 62
    line [54, 57, 58, 59, 61, 60, 60]
```

2026-12-18 54 → 2027-01-01 60（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a39522edf1ab` · [字段定义](../../DATASET.md)*
