# PerryLink/dsh-data-quality

⭐ 56 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-data-quality) · [官网](https://www.npmjs.com/package/dsh-data-quality) · 个人维护 · 中文 README

**给 DeepSeek Harness agent 提供确定性数据画像/清洗/核查的插件**

面向 DeepSeek Harness 的社区插件，提供 data_profile、data_clean、data_verify、data_report 四个工具与 ctx.dataQuality 服务。读取工作区内 CSV/TSV/JSON/JSONL（含 .gz，Office 经可选 OfficeKit），在 harness 进程内用纯 TypeScript 做行列统计、缺失/重复检测、声明式清洗规则、行级核查规则与 DAMA 六维计分卡；每次运行把报告写入 data_quality 存储域并返回可回查的 reportKey。无网络、无凭据、无模型调用；单次加载上限 maxRows 200000、64MB，accuracy 在未声明 schema 时报 undetermined。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个工具：数据画像、声明式清洗、行规则核查、报告回读
- 每次运行持久化报告并返回 reportKey，数字可凭键回查（verifyCitations）
- 纯 harness 进程内 TypeScript 计算：无网络、无凭据、无模型调用
- DAMA 六维计分卡，支持行业 preset 与 schema 契约

## 适用场景

- 让 agent 对工作区里的 CSV/JSONL 数据集生成画像与质量计分卡
- 按声明式规则清洗数据并保留逐规则审计日志
- 核查 agent 生成文档中引用的数字是否与数据集快照一致
- 渲染自包含离线 HTML 质量报告供交付归档

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的确定性数据质量插件：四个工具（画像/清洗/核查/报告）、schema 契约与质量门禁、可追溯报告、离线 HTML、命令与可选 Web 卡片，全部围绕 harness 进程内的纯 TypeS
> L42: 给模型一份工作区数据（CSV/TSV/JSON/JSONL 及其 `.gz` 变体，或经可选 OfficeKit 的 Office 工作簿），`dsh-data-quality` 先把它读成结构化数据集，再用纯函数算出你应该知道的
> L93: - **`ctx.dataQuality` 服务** —— 其他插件可选消费的 Cordis 服务（`inject = ['dataQuality']`）。实现冻结的 `verifyCitations(request)` 契约，以

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-data-quality 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-20"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-11-21 54 → 2026-12-20 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b4739babb99e` · [字段定义](../../DATASET.md)*
